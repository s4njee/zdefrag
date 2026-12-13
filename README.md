<div align="center">

<img src="assets/icon.png" alt="zdefrag icon: a dark hard drive with gold connector pins" width="240">

# zdefrag

**Put scattered files back together, so your ZFS hard drives can read them at full speed again.**

[![Status: pre-alpha](https://img.shields.io/badge/status-pre--alpha-orange.svg)](#project-status)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![OpenZFS 2.2+](https://img.shields.io/badge/OpenZFS-2.2%2B-2A5DB0.svg)](https://openzfs.org/)
[![Platform: Linux](https://img.shields.io/badge/platform-Linux-FCC624.svg?logo=linux&logoColor=black)](#what-youll-need)

[The problem](#the-problem) ·
[How it works](#how-it-works) ·
[Is it for me?](#is-it-for-me) ·
[Safety](#keeping-your-files-safe) ·
[Usage](#usage) ·
[FAQ](#faq) ·
[Technical design](docs/DESIGN.md)

</div>

---

> [!WARNING]
> **zdefrag isn't ready to use yet.** It is still being designed, and there is nothing to install.
> This page describes how it is meant to work. Whatever tools you use, always keep a backup.

## The problem

Imagine a book whose pages have been shuffled and spread across a library. Every page is still there,
but reading it means walking to a different shelf each time you turn one.

The same thing can happen to files on a hard drive. Instead of sitting in one continuous stretch, a
file ends up in thousands of pieces all over the disk. This is called **fragmentation**. A hard drive
has to physically move a part to reach each piece, so badly scattered files can be much slower to read.

[ZFS](https://openzfs.org/) is a storage system popular on home servers and NAS boxes, prized for
protecting data from corruption. Part of how it does that is never overwriting data in place: every
change is written somewhere new. That is great for safety, but files can scatter over time, and ZFS
has no "defragment" button to tidy them up.

**zdefrag is being built to be that button.**

## How it works

You need a second, fast drive with some free space, such as an SSD. zdefrag uses it as a temporary
workbench, called the **scratch drive**.

```mermaid
flowchart LR
    A["<b>1. Find</b><br/>the most<br/>scattered files"] --> B["<b>2. Copy</b><br/>them to the<br/>scratch drive"]
    B --> C["<b>3. Check</b><br/>every copy<br/>is perfect"]
    C --> D["<b>4. Clear</b><br/>the scattered<br/>originals"]
    D --> E["<b>5. Write back</b><br/>each file in<br/>one smooth pass"]
```

Writing a file back in one go lets ZFS place its pieces side by side. zdefrag starts with the worst
files, so you get most of the benefit without moving everything. It then measures them again and
shows you the before and after.

With OpenZFS 2.4 or newer, you can also skip the scratch drive and have ZFS rewrite files in place.
This works best when your storage has plenty of free space.

## Is it for me?

| 👍 Likely to help | 👎 Unlikely to help |
|---|---|
| Your ZFS storage uses **spinning hard drives** | Your storage is all **SSDs**, where scattered files barely matter |
| You keep **large files**: videos, backups, disk images | You mostly have small files |
| Files arrived **slowly or out of order**, as with torrents and recordings | Files were copied over in one go |
| You have **some free space** to work with | Your storage is **over 90% full**; free up space first |

## Keeping your files safe

zdefrag moves real files, so safety comes first in the design:

- **Checked before anything is removed.** An original is only deleted once its copy has been read
  back and confirmed identical.
- **Checked again on the way back.** A file only takes its real name once it is complete and verified.
- **Recovers from crashes.** A running log records every step, so one command can pick up
  after a crash or power cut.
- **Stays out of the way.** Files in use are skipped, and it won't run while ZFS is checking or
  repairing your drives unless you tell it to.
- **Lets you look first.** A preview mode shows what would happen without touching a file.

> [!IMPORTANT]
> When using a scratch drive, each file is **briefly missing** from its usual place until it has been
> written back. For very large files that can take minutes. If that's a problem, use the in-place
> mode instead.

The full list of safeguards is in the [safety model](docs/DESIGN.md#safety-model).

## What you'll need

- **Linux** with **OpenZFS 2.2 or newer** (2.4 or newer for the in-place mode)
- **Administrator (root) access**
- **Python 3.10 or newer**, with no extra packages
- **A scratch drive** with at least enough free space for your largest file, and ideally much more
  (not needed for the in-place mode)

## Usage

> [!NOTE]
> These commands are a preview of the plan. They don't work yet and may change before the first release.

**1. See which files are scattered.** This only looks; it changes nothing.

```sh
sudo zdefrag scan /tank/media --min-size 256M --top 50
```

**2. Preview a run** without touching any files.

```sh
sudo zdefrag run /tank/media --scratch /mnt/nvme/zdefrag --max-total 2T --dry-run
```

**3. Do it for real.**

```sh
sudo zdefrag run /tank/media --scratch /mnt/nvme/zdefrag --max-total 2T
```

**Interrupted?** Pick up where it left off.

```sh
sudo zdefrag resume --scratch /mnt/nvme/zdefrag
```

<details>
<summary><b>More commands and example output</b></summary>

```sh
# Move files in smaller batches
sudo zdefrag run /tank/media --scratch /mnt/nvme/zdefrag --batch-size 500G --max-total 2T

# Rewrite in place, with no scratch drive (OpenZFS 2.4+)
sudo zdefrag run /tank/media --mode rewrite --max-total 2T

# Check on an interrupted run
sudo zdefrag status --scratch /mnt/nvme/zdefrag
```

What a scan might look like (made-up numbers):

```
 MEAN_EXTENT   EXTENTS   BREAKS/GiB      SIZE  PATH
     1.1 MiB    27,412       1003.9    26.8G  /tank/media/movies/some.film.2160p.mkv
     2.4 MiB     6,880        420.1    16.3G  /tank/media/tv/show/s01e01.mkv
    96.0 MiB        38          4.1     3.6G  /tank/media/music/archive.flac.tar
     3.5 GiB         2          0.3     7.0G  /tank/media/iso/distro.iso
```

`EXTENTS` is the number of separate pieces a file is in, so fewer is better. `MEAN_EXTENT` is the
average size of a piece, so bigger is better. The worst files are listed first.

</details>

## Limitations

- **It can't work miracles on a full pool.** Files can only be joined up if there are big enough gaps
  to put them in. Aim to stay under 80% full.
- **Snapshots get in the way.** A snapshot keeps the old copy of a file, so rewriting that file uses
  *more* space. zdefrag refuses these datasets unless you override it.
- **Shared data stops being shared.** If ZFS is saving space by storing identical data once (block
  cloning or deduplication), rewriting a file gives it its own full copy.
- **Encrypted data needs care.** Files on the scratch drive would no longer be protected by ZFS
  encryption, so that mode requires an encrypted scratch drive and your explicit permission.
- **Only regular files are handled.** ZFS volumes (zvols) and ZFS's internal metadata are left alone.

## FAQ

<details>
<summary><b>Isn't ZFS supposed to not need defragmenting?</b></summary>

ZFS copes with fragmentation better than most systems, and on SSDs you can ignore it. But it has no
way to *undo* fragmentation once it happens. On hard drives, some habits, such as downloading large
torrents, can leave files in a great many pieces.
</details>

<details>
<summary><b>Can't I just copy the file and delete the original?</b></summary>

Often not. Newer versions of ZFS can make a "copy" that simply points to the same scattered data, so
nothing actually moves. Passing the file through a different drive forces it to be written fresh.
</details>

<details>
<summary><b>Will this lower the <code>FRAG</code> number in <code>zpool list</code>?</b></summary>

Maybe a little, maybe not at all. That number describes how broken up your *empty* space is, not your
files. zdefrag measures the files themselves and reports the change after each run.
</details>

<details>
<summary><b>How long will it take?</b></summary>

Roughly as long as it takes to read the chosen files from your storage once and write them back once.
Scanning is fast compared with moving data. You can limit how much is moved with `--max-total`.
</details>

## Project status

- [x] Design and theory
- [ ] Measure how scattered a file is
- [ ] `scan`: list the most scattered files
- [ ] `run`, `resume` and `status`: defragment using a scratch drive
- [ ] In-place mode, with no scratch drive
- [ ] Automated tests on throwaway storage pools
- [ ] Before-and-after speed benchmarks
- [ ] Speed limits and scheduled hours

## Learn more and contribute

Curious about the details? The **[technical design](docs/DESIGN.md)** covers how ZFS places data, how
fragmentation is measured, the full safety model and the tech stack.

Issues and pull requests are welcome. Sample `zdb` output from unusual pool layouts (dRAID, special
vdevs, gang-heavy pools) is especially useful.

## License

[MIT](LICENSE)
