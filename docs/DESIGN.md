# zdefrag design

How zdefrag works under the hood, and why it is built this way. For a plain-language overview, start
with the [README](../README.md).

> [!NOTE]
> zdefrag is in the design phase. This document describes the intended design, not finished software.

**Contents:** [Why ZFS needs this](#why-zfs-needs-this) ·
[Theory of operation](#theory-of-operation) ·
[Safety model](#safety-model) ·
[Tech stack](#tech-stack)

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

