<div align="center">

# zdefrag

**File-level defragmentation for OpenZFS, using a fast scratch drive as a staging area.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![OpenZFS 2.2+](https://img.shields.io/badge/OpenZFS-2.2%2B-2A5DB0.svg)](https://openzfs.org/)
[![Platform: Linux](https://img.shields.io/badge/platform-Linux-FCC624.svg?logo=linux&logoColor=black)](#requirements)
[![Status: pre-alpha](https://img.shields.io/badge/status-pre--alpha-orange.svg)](#roadmap)

[Why](#why-zfs-needs-this) ·
[Theory](#theory-of-operation) ·
[Safety](#safety-model) ·
[Tech stack](#tech-stack) ·
[Usage](#usage) ·
[Limitations](#limitations) ·
[FAQ](#faq)

</div>

---

> [!WARNING]
> **zdefrag is in the design phase.** This README describes the intended design. Do not run it against
> data you cannot afford to lose until a tagged release exists. The design is built around a verified
> second copy and a crash-safe journal, but nothing replaces a backup.

## What it is

ZFS has no `defrag` command, and it can't have one in the traditional sense. **zdefrag** gets close:

1. **Measures** how fragmented each file really is by reading its block pointers with `zdb`.
2. **Ranks** files by fragmentation and picks the worst offenders.
3. **Rewrites** them as one sequential stream, so ZFS lays their records down contiguously.
   A scratch drive (an NVMe SSD, say) holds a verified copy while the original's space is freed.

The result is fewer seeks when reading large files from spinning disks: media libraries, ISOs,
backups, VM images, and anything that was written slowly, out of order, or into a nearly full pool.

---

## Why ZFS needs this

### ZFS is copy-on-write, so nothing is ever rewritten in place

Every change to a block in ZFS writes a **new** copy somewhere else and updates the parent block
pointer. That parent then also changes, and so on up the tree to the uberblock. This gives ZFS
atomic transactions, cheap snapshots and end-to-end checksums. The price is that a file's
physical layout is decided **at the moment each record is written** and never revisited.

### How files end up fragmented

ZFS groups writes into *transaction groups* (txgs), synced every few seconds. Each record is
allocated from whichever **metaslab** the allocator favours at sync time. A file ends up
contiguous only if its records reach the allocator together. Common workloads break that:

| Workload | Why it fragments |
|---|---|
| **BitTorrent / P2P downloads** | Pieces arrive in random order over hours or days, across thousands of txgs. Neighbouring records in the file can end up gigabytes apart on disk. |
| **Slow sequential writers** (recorders, downloads, log files) | Every txg allocates only a few records, interleaved with everything else the pool is writing. |
| **Random overwrites** (VM images, databases) | Copy-on-write moves each overwritten record to a new location. |
| **Nearly full pools** | As metaslabs fill, the allocator falls back from first-fit to best-fit. It then places records in whatever small holes remain. |

On SSDs this barely matters. On **HDD-backed raidz vdevs**, every discontinuity between records is a
potential seek on *every* member disk. A badly fragmented file can read at a fraction of the
pool's sequential throughput, and scrubs and resilvers of that data slow down too.

### Why existing tools don't solve it

| Approach | Problem |
|---|---|
| `zpool list` → `FRAG` | Measures **free-space** fragmentation, not file fragmentation. It can't tell you which files are slow to read. |
| `filefrag` / `FIEMAP` | Not supported by ZFS. |
| `cp file file.new && mv file.new file` | On pools with **block cloning** (OpenZFS 2.2+), `cp` uses `copy_file_range` and *clones* the block pointers. No data is rewritten and nothing gets defragmented. |
| `zfs send \| zfs recv` | Works per dataset, not per file, and needs enough free space for a full second copy. Not practical on a full pool. |
| Block-pointer rewrite (BPR) | The long-discussed in-place solution. It was never implemented because snapshots, clones, dedup and checksums in parent blocks make it very hard. |
| `zfs rewrite` (OpenZFS 2.4+) | A good primitive, and zdefrag supports it as a mode. Used alone, it has no selection logic, no measurement, and no way to free space before reallocating it. |

---

## Theory of operation

### 1. Two kinds of fragmentation

zdefrag separates two things that are often confused:

- **File (data) fragmentation**: a file's records are scattered across the disk. This is what hurts
  sequential reads, and it's what zdefrag **measures and fixes**.
- **Free-space fragmentation**: the pool's empty space is split into many small holes. This is what `zpool list`
  reports as `FRAG` (a weighted score of free-segment sizes per metaslab). It hurts future
  writes. zdefrag can **only indirectly** improve it.

### 2. Measuring file fragmentation with `zdb`

On ZFS, a file's inode number is its **object number** inside its dataset. So:

```sh
zdb -ddddd pool/dataset <inode> [<inode> ...]
```

dumps every block pointer of the file. Each data (L0) block has a DVA (Data Virtual Address):

```
   L0 DVA[0]=<vdev:offset:asize>
```

Block pointers are sorted by logical file offset, and two consecutive records count as **physically
contiguous** when

```
next.vdev == prev.vdev  &&  next.offset == prev.offset + prev.asize
```

`asize` is the allocated size *including raidz parity and padding*. So the test works the same on
mirrors, raidz1/2/3 and plain disks. A maximal run of contiguous records is an **extent**. Per file,
zdefrag computes:

| Metric | Meaning |
|---|---|
| `records` | Number of L0 data blocks |
| `extents` | Number of physically contiguous runs |
| `mean_extent` | Average extent size in bytes. **The main ranking signal.** |
| `breaks_per_gib` | Discontinuities per GiB of logical data, roughly the seeks needed to read it |
| `gang` | Gang blocks (records split because no free segment was large enough). Always counted as breaks. |

A perfectly laid out 20 GiB file has 1 extent. A torrent-downloaded one can have tens of thousands.

Object numbers are batched, many per `zdb` invocation, because opening a large pool is the
expensive part of a `zdb` call.

### 3. Fixing it: sequential rewrite

ZFS *will* lay a file out contiguously if its records arrive at the allocator as one fast
sequential stream. The metaslab allocator keeps allocating from the same metaslab and cursor
until that metaslab can't satisfy the request. So a fragmented file is fixed by writing it again, in
one go, as fast as possible.

### 4. Why a scratch drive

zdefrag's default mode stages files through a separate fast device (an NVMe SSD, say) instead of
copying within the pool:

1. **It frees space before allocating.** On a nearly full pool, writing a new copy next to the
   old one competes for the same scarce free space. Evacuating a batch first and freeing the originals
   gives the allocator more room, and at high fill levels a few percent of free space changes
   allocator behaviour a lot.
2. **It defeats block cloning on purpose.** Data that comes back from a different filesystem must be
   physically written. It can't be cloned.
3. **The HDDs only stream writes.** During write-back the pool's disks do pure sequential writes,
   with reads served from flash. Reading and writing the same raidz vdev at once (an in-pool
   copy) makes the heads thrash and fragments the result.
4. **There is always a verified second copy.** The original is only removed after the scratch copy
   has been fully written, `fsync`ed, dropped from the page cache, re-read, and hash-verified.

### 5. The pipeline

```mermaid
flowchart LR
    A[scan<br/>zdb block pointers] --> B[rank<br/>worst mean extent first]
    B --> C[batch<br/>fits scratch + reserve]
    C --> D[copy out<br/>pool → scratch<br/>SHA-256]
    D --> E[verify<br/>re-read scratch]
    E --> F[unlink originals<br/>wait for frees]
    F --> G[write back<br/>scratch → pool tmp]
    G --> H[verify + restore metadata<br/>atomic rename]
    H --> I[rescan<br/>report before/after]
```

Each file moves through a state machine recorded in an append-only, `fsync`ed journal on the scratch
drive:

```mermaid
stateDiagram-v2
    [*] --> PLANNED
    PLANNED --> COPIED: copy out + verify
    COPIED --> REMOVED: unlink original
    REMOVED --> RESTORED: write back + verify + rename
    RESTORED --> DONE: delete scratch copy
    COPIED --> DONE: abort (original untouched)
    DONE --> [*]
```

A crash or power loss at any point can be recovered with `zdefrag resume`. The journal says exactly
which files exist only on scratch and must be written back.

### 6. Rewrite mode (no scratch)

On OpenZFS 2.4+, `--mode rewrite` calls `zfs rewrite` on each selected file instead. ZFS
reallocates the file's blocks in place while keeping its identity (same inode, open handles stay
valid, no metadata to restore). It's simpler and has no window where the file is missing. It doesn't
free space first, so it works best on pools with comfortable headroom. Measurement, ranking and
before/after reporting work the same in both modes.

---

## Safety model

zdefrag deletes and recreates user files, so safety is the core of the design, not an add-on.

| Guard | Behaviour |
|---|---|
| **Verified copy before delete** | SHA-256 (OpenSSL, about 2 GB/s with SHA-NI) is computed while streaming out, then checked against a cache-dropped re-read of the scratch copy. Any mismatch aborts that file with the original untouched. |
| **Verified write-back** | The pool copy is written to a hidden temp name in the same directory, `fsync`ed, hash-checked, given back its metadata, then `rename()`d over the target. A partial file never appears under the real name. |
| **Metadata captured in the journal** | Owner, group, mode, atime/mtime and all extended attributes (including POSIX ACLs) are saved in the journal. They don't depend on the scratch filesystem's xattr support. |
| **Crash-safe journal** | Append-only JSONL on the scratch drive, `fsync`ed on every state change. `zdefrag resume` finishes or rolls back every in-flight file. |
| **Clean interrupt** | `Ctrl-C` finishes the current I/O, writes back every file in the batch that is already evacuated, then exits. |
| **Open files skipped** | `/proc/*/fd` is checked so files held open by any process (a torrent client still seeding, a media server streaming) are left alone. |
| **Hard links skipped** | Files with `nlink > 1` are skipped, so other names never silently diverge. |
| **Snapshot check** | If a dataset has snapshots, rewriting doesn't free the old blocks; it only consumes more space. zdefrag refuses such datasets unless you pass `--allow-snapshots`. |
| **Scrub/resilver check** | Refuses to run while the pool is scrubbing or resilvering (`--allow-scrub` to override). Competing I/O makes both slower and the result worse. |
| **Space reserve** | Before each write-back, pool and scratch free space are checked against a configurable reserve. If the pool fills up from another writer, zdefrag stops and keeps the remaining files safely on scratch. |
| **Dry run** | `--dry-run` plans and reports without touching a single file. |

> [!IMPORTANT]
> **Scratch mode makes each file briefly disappear from the pool** while it is being written back.
> Applications that look for the file during that window (seconds to minutes for very large files)
> won't find it. Use `--mode rewrite` where that is unacceptable.

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| **Language** | Python 3.10+, **standard library only** | Runs on any ZFS host with no `pip install`. Throughput is bound by disks, not the interpreter. A single file is easy to audit before you trust it with your data. |
| **Block-map source** | `zdb -ddddd` | The only supported way to read a file's DVAs from userspace. Read-only and works on an imported pool. |
| **Pool/dataset control** | `zfs`, `zpool` CLIs (`list`, `get`, `status`, `sync`, `rewrite`) | Stable, scriptable interfaces. No `libzfs` ABI coupling. |
| **Integrity** | `hashlib.sha256` (OpenSSL backend) | Hardware-accelerated on modern x86 and ARM, faster than BLAKE2 in CPython. |
| **I/O** | Large buffered `read`/`write`, `fsync`, `posix_fadvise(DONTNEED)` | Sequential streams for the allocator. Cache-dropping makes sure verification reads hit the device, not RAM. |
| **Open-file detection** | `/proc/<pid>/fd` scan | No dependency on `lsof`/`fuser`, and it sees every process when run as root. |
| **Journal** | Append-only JSON Lines + `fsync` | Human-readable, grep-able, crash-tolerant (a torn last line is ignored). |
| **Scratch filesystem** | Any local filesystem: ext4, XFS, Btrfs, or another ZFS pool | Only stores file data. Metadata lives in the journal. |
| **Tests** | `pytest` + file-backed throwaway pools (`truncate` + `zpool create`) | Fragmentation is induced on purpose by interleaving writes, then measured before and after. Real pools are never touched. |

---

## Requirements

- Linux with **OpenZFS 2.2+** (`--mode rewrite` needs **2.4+**)
- **root** (`zdb` needs direct pool access, and file metadata restoration needs `chown`)
- A scratch filesystem with free space at least the size of the largest file you want to defragment,
  ideally much more (one batch)
- Python 3.10+

## Usage

> [!NOTE]
> Planned interface, subject to change before the first release.

```sh
# 1. Measure: rank files under a path by fragmentation (read-only)
sudo zdefrag scan /tank/media --min-size 256M --top 50

# 2. Preview what a run would do
sudo zdefrag run /tank/media --scratch /mnt/nvme/zdefrag \
     --batch-size 500G --max-total 2T --dry-run

# 3. Defragment the worst files, staging through the scratch drive
sudo zdefrag run /tank/media --scratch /mnt/nvme/zdefrag \
     --batch-size 500G --max-total 2T

# Alternative: in-place rewrite, no scratch, no missing-file window (OpenZFS 2.4+)
sudo zdefrag run /tank/media --mode rewrite --max-total 2T

# Inspect or recover an interrupted run
sudo zdefrag status --scratch /mnt/nvme/zdefrag
sudo zdefrag resume --scratch /mnt/nvme/zdefrag
```

Example `scan` output (illustrative):

```
 MEAN_EXTENT   EXTENTS   BREAKS/GiB      SIZE  PATH
     1.1 MiB    27,412       1003.9    26.8G  /tank/media/movies/some.film.2160p.mkv
     2.4 MiB     6,880        420.1    16.3G  /tank/media/tv/show/s01e01.mkv
    96.0 MiB        38          4.1     3.6G  /tank/media/music/archive.flac.tar
     3.5 GiB         2          0.3     7.0G  /tank/media/iso/distro.iso
```

---

## Limitations

zdefrag is honest about what is and isn't possible on ZFS:

- **It can't fully defragment free space.** If a pool is 90%+ full, the free space is fragmented
  by definition, and rewritten files can only be as contiguous as the holes allow. Freeing space
  helps more than anything else. Aim for under 80% full.
- **Snapshots pin blocks.** Rewriting a file that a snapshot references doubles its space usage and
  frees nothing. Destroy unneeded snapshots first, or exclude those datasets.
- **Block-cloned and deduplicated data** shares physical blocks with other files. Rewriting one copy
  breaks the sharing and uses more space.
- **Metadata isn't touched.** Directories, dnodes and indirect blocks stay where they are.
- **Files only.** zvols are out of scope.
- **Encrypted datasets** work in rewrite mode. Scratch mode would put plaintext on the scratch drive,
  so it requires an encrypted scratch filesystem and an explicit `--allow-plaintext-scratch`.

## Roadmap

- [x] Design and theory
- [ ] `zdb` block-map parser and fragmentation metrics
- [ ] `scan` command with ranked report
- [ ] Journaled scratch pipeline (`run`, `resume`, `status`)
- [ ] `--mode rewrite` via `zfs rewrite`
- [ ] Test suite on file-backed pools with induced fragmentation
- [ ] Before/after benchmark report (sequential read throughput)
- [ ] Rate limiting / scheduling windows (`--io-limit`, `--only-between 01:00-07:00`)

## FAQ

<details>
<summary><b>Isn't ZFS supposed to not need defragmentation?</b></summary>

ZFS handles fragmentation better than most filesystems: large records, aggregated txg writes and
metaslab weighting all help. But copy-on-write has no mechanism to *undo* fragmentation once it
exists, and workloads like BitTorrent produce it on purpose. On SSDs you can ignore it. On HDD raidz you
often can't.
</details>

<details>
<summary><b>Will this lower the <code>FRAG</code> number in <code>zpool list</code>?</b></summary>

Maybe a little, maybe not at all. `FRAG` describes free space, and zdefrag targets file layout. The
metric that matters is the per-file `mean_extent` (and read throughput), which zdefrag reports before
and after every run.
</details>

<details>
<summary><b>Why not just copy everything off and back?</b></summary>

That works if you have the space and the downtime. zdefrag does the same thing incrementally,
worst files first, in batches that fit your scratch drive, with verification and resume. You get
most of the benefit from a small fraction of the data.
</details>

<details>
<summary><b>How long does it take?</b></summary>

Roughly the time to write the selected data once to the pool at sequential speed, plus reading it
once from the pool. Scanning is fast compared to moving data, because `zdb` reads only metadata.
</details>

## Contributing

Issues and pull requests are welcome, especially `zdb` output samples from unusual pool layouts
(dRAID, special vdevs, gang-heavy pools) to harden the parser.

## License

[MIT](LICENSE)
