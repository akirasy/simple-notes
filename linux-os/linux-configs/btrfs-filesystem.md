---
title  : Btrfs Filesystem
layout : default
parent : Settings & Configs
---

# {{ page.title }}
{: .no_toc }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Introduction

Btrfs (B-tree File System) is a modern copy-on-write (COW) filesystem for Linux, designed for fault tolerance, self-healing, and easy administration. It supports advanced features like snapshots, subvolumes, transparent compression, and integrated multi-device RAID.

## Basic Commands

- **Mount the top-level Btrfs partition:**

  ```bash
  sudo mount /dev/sdX /mnt/btrfs
  ```

- **Create a Btrfs filesystem:**

  ```bash
  sudo mkfs.btrfs -L mylabel /dev/sdX
  ```

- **List subvolumes:**

  ```bash
  sudo btrfs subvolume list /mnt/btrfs
  ```

- **Create a subvolume:**

  ```bash
  sudo btrfs subvolume create /mnt/btrfs/@home
  ```

- **Create a read-only snapshot:**

  ```bash
  sudo btrfs subvolume snapshot -r /mnt/source /mnt/snapshots/snap_ro
  ```

- **Rename (or move) a subvolume:**

  Btrfs has no `btrfs subvolume rename` command—use standard `mv` on the mounted filesystem:

  ```bash
  sudo mv /mnt/btrfs/@old_name /mnt/btrfs/@new_name
  ```

  > **Notes:**
  > * `mv` works atomically within the same Btrfs mount point.
  > * If the subvolume is currently mounted (e.g., `/` or `/home`), mount the top-level subvolume (`subvolid=5`) to a temporary directory, rename it there, and update `/etc/fstab` (and bootloader `rootflags=subvol=...` if applicable).

- **Delete a subvolume:**

  ```bash
  sudo btrfs subvolume delete /path/to/subvolume
  ```

  > Nested subvolumes must be deleted first. Run `btrfs subvolume list` and delete them individually.

## Essential `btrfs filesystem` Commands

| Command | Purpose |
| :--- | :--- |
| `btrfs filesystem usage /mnt` | Detailed breakdown of allocated vs. unallocated space for Data, Metadata, and System chunks (preferred over standard `df`). |
| `btrfs filesystem df /mnt` | Compact block-group allocation summary. |
| `btrfs filesystem show` | Lists Btrfs filesystems, UUIDs, labels, and device IDs (`devid`). |
| `btrfs filesystem sync /mnt` | Flushes pending buffered changes to disk and triggers background cleaner work. |
| `btrfs filesystem defrag -r -v /mnt/dir` | Rewrites fragmented file extents; supports `-c` (e.g., `-czstd`) to recompress files. |
| `btrfs filesystem resize <size> /mnt` | Grows or shrinks a filesystem (`max`, `+10G`, `-5G`, or `1:max` for a specific `devid`). |
| `btrfs filesystem du /path` | Reports total, exclusive, and shared bytes accounting for CoW/reflink sharing. |

## Understanding `no-commit` and Automatic Cleanup

When deleting a subvolume, Btrfs outputs:

```text
Delete subvolume (no-commit): '/mnt/subvol'
```

### How It Works

* **Immediate namespace removal:** The subvolume disappears from the directory tree immediately.
* **What `no-commit` means:** By default, `btrfs subvolume delete` does **not** force a full transaction commit before returning. If the system crashes or loses power before the transaction commits, the deleted subvolume may reappear on reboot.
  * To force an immediate transaction commit during deletion, pass `-c` (`--commit-after`) or `-C` (`--commit-each`).
* **Automatic background cleanup:** Even if you never run `btrfs filesystem sync` or `btrfs subvolume sync`, the kernel's `btrfs-cleaner` thread automatically runs in the background to walk the deleted subvolume's B-tree and free unshared data extents.

## Monitoring Large Subvolume Deletion Progress

Btrfs does not expose a percentage progress bar for subvolume deletion. Instead, verify completion using these three checks before shutting down or rebooting:

### Check 1: List Pending Deleted Subvolumes

```bash
sudo btrfs subvolume list -d /mnt
```

* The `-d` flag shows deleted subvolumes still queued for background cleanup.
* **Done when:** Your deleted subvolume no longer appears in this output.

### Check 2: Watch Free Space Reclaim Live

```bash
watch -n 2 sudo btrfs filesystem usage /mnt
```

* Monitors unallocated and free space every 2 seconds as extents are released.
* **Done when:** Free/unallocated space stops climbing and stabilizes.

### Check 3: Wait for Cleanup to Finish (Blocking)

```bash
sudo btrfs subvolume sync /mnt
```

* Unlike `btrfs filesystem sync` (which flushes pending writes), `btrfs subvolume sync` **blocks and waits** until all currently queued subvolume deletions have finished cleaning.
* Ideal to run right before shutting down, rebooting, or running automated scripts.

### Optional: Verify Kernel Cleaner Activity

```bash
ps -ef | grep -E 'btrfs-cleaner|btrfs-transacti'
```

If cleanup seems unusually slow or stalled, inspect kernel logs for I/O contention or concurrent maintenance tasks (`btrfs balance` or `btrfs scrub`):

```bash
sudo dmesg -T | tail -n 30
```

## Maintenance & Space Reclamation ("Cleaning")

In Btrfs, "cleaning" typically involves four distinct operations:

1. **Flush pending transactions & trigger cleaner:**

   ```bash
   sudo btrfs filesystem sync /mnt
   ```
2. **Defragment and recompress files:**

   ```bash
   sudo btrfs filesystem defrag -r -f -czstd /mnt/path
   ```
3. **Compact underutilized block groups (Balance):** Use usage filters (`-dusage` / `-musage`) so Btrfs only rewrites sparse chunks rather than the entire filesystem:

   ```bash
   sudo btrfs balance start -dusage=50 -musage=50 /mnt
   ```
4. **Verify data & metadata checksums (Scrub):**

   ```bash
   sudo btrfs scrub start /mnt
   sudo btrfs scrub status /mnt
   ```