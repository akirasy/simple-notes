---
title  : Debootstrap Install
layout : default
parent : Debian
---

# {{ page.title }}
{: .no_toc }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}


## Manual Install with `debootstrap` on Btrfs

For a simpler or more standard setup, it is usually easier to boot into live Debian media with a desktop environment and follow the onscreen installer. Use this `debootstrap` guide when you want manual control over Btrfs subvolumes, mount options, or an external bootloader.

### 1. Prepare Btrfs Subvolumes, EFI, and Swap

Assume your partitions are:
* **EFI System Partition (FAT32):** `/dev/<efi-part>` (e.g., 512 MB–1 GB)
* **Swap Partition:** `/dev/<swap-part>` (e.g., 32 GB)
* **Btrfs Partition:** `/dev/<btrfs-part>`

Mount the top-level Btrfs tree (`subvolid=5`) and create your subvolumes (combine root and home into one subvolume by only creating `@debian`, or split them with `@debian` and `@debian-home`):

```bash
mkdir -p /mnt/btrfs /mnt/debian
mount -o subvolid=5 /dev/<btrfs-part> /mnt/btrfs

btrfs subvolume create /mnt/btrfs/@debian
# Optional: create a separate home subvolume instead of keeping /home inside @debian
btrfs subvolume create /mnt/btrfs/@debian-home

umount /mnt/btrfs
```

### 2. Mount Target Filesystems

Mount `@debian` at `/mnt/debian`, then mount your optional `@debian-home` subvolume and your EFI partition:

```bash
mount -o subvol=@debian,compress=zstd:1,noatime /dev/<btrfs-part> /mnt/debian

# Optional if using a separate home subvolume:
mkdir -p /mnt/debian/home
mount -o subvol=@debian-home,compress=zstd:1,noatime /dev/<btrfs-part> /mnt/debian/home

# Mount EFI partition
mkdir -p /mnt/debian/boot/efi
mount /dev/<efi-part> /mnt/debian/boot/efi
```

### 3. Run `debootstrap`

Bootstrap the base Debian system into `/mnt/debian`:

```bash
debootstrap stable /mnt/debian http://deb.debian.org/debian
```

### 4. Bind-Mount Virtual Filesystems & `chroot`

Bind-mount `/dev`, `/proc`, `/sys`, and `/run` so `apt`, `systemd`, and device tools work inside the `chroot`:

```bash
mount --rbind /dev /mnt/debian/dev
mount --make-rslave /mnt/debian/dev
mount --rbind /proc /mnt/debian/proc
mount --make-rslave /mnt/debian/proc
mount --rbind /sys /mnt/debian/sys
mount --make-rslave /mnt/debian/sys
mount --bind /run /mnt/debian/run
mount --make-slave /mnt/debian/run

chroot /mnt/debian /bin/bash --login
```

### 5. Configure System Inside `chroot`

1. **Check UUIDs and write `/etc/fstab`:**
   ```bash
   blkid
   ```
   Populate `/etc/fstab` using your actual UUIDs (omit the `/home` line if `/home` stays inside `@debian`):
   ```text
   # <file system>          <mount point>  <type>  <options>                                     <dump>  <pass>
   UUID=<BTRFS-UUID>        /              btrfs   subvol=@debian,compress=zstd:1,noatime        0       0
   UUID=<BTRFS-UUID>        /home          btrfs   subvol=@debian-home,compress=zstd:1,noatime   0       0
   UUID=<EFI-UUID>          /boot/efi      vfat    umask=0077                                    0       1
   UUID=<SWAP-UUID>         none           swap    sw                                            0       0
   ```

2. **Set hostname and `/etc/hosts` (prevents `sudo: unable to resolve host`):**
   ```bash
   echo "debian-box" > /etc/hostname
   cat <<'EOF' > /etc/hosts
   127.0.0.1       localhost
   127.0.1.1       debian-box
   ::1             localhost ip6-localhost ip6-loopback
   EOF
   ```

3. **Configure timezone and locales:**
   ```bash
   dpkg-reconfigure tzdata
   apt update
   apt install -y locales
   dpkg-reconfigure locales
   ```

4. **Enable APT components (`contrib`, `non-free`, `non-free-firmware`) if needed:**
   ```bash
   cat <<'EOF' > /etc/apt/sources.list
   deb [http://deb.debian.org/debian](http://deb.debian.org/debian) stable main contrib non-free non-free-firmware
   deb [http://security.debian.org/debian-security](http://security.debian.org/debian-security) stable-security main contrib non-free non-free-firmware
   deb [http://deb.debian.org/debian](http://deb.debian.org/debian) stable-updates main contrib non-free non-free-firmware
   EOF
   apt update
   ```

5. **Install kernel, Btrfs tools, firmware, and base utilities:**
   ```bash
   apt install -y linux-image-amd64 btrfs-progs sudo network-manager
   ```

6. **Set root password, create user, and generate machine ID:**
   ```bash
   passwd
   adduser <username>
   usermod -aG sudo <username>
   systemd-machine-id-setup
   ```

---

## Bootloader Setup

Choose **one** of the two paths below depending on whether Debian or another OS (such as Gentoo) owns the bootloader.

### Option A: Install GRUB Inside Debian (Standalone / Debian-Managed Boot)

If Debian is managing its own UEFI GRUB bootloader (with `/boot/efi` mounted):

```bash
apt install -y grub-efi-amd64
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=debian
update-grub
```

### Option B: Bootloader Managed by Another OS (Do NOT Install GRUB)

When another OS (like Gentoo) manages GRUB on the EFI System Partition:
* **Do not** install `grub-efi-amd64`, `grub-pc`, or `grub-common` inside Debian.
* **Do not** run `grub-install` or overwrite `/boot/efi/EFI/...` entries owned by the primary OS.
* If `grub-*` is ever accidentally pulled in, remove it and prevent reinstallation:
  ```bash
  apt purge -y 'grub*'
  apt autoremove -y
  ```

Instead, add a custom entry on the **host OS managing GRUB** (for example `/etc/grub.d/40_custom` on Gentoo):

```text
menuentry "Debian GNU/Linux (@debian on Btrfs)" {
    insmod btrfs
    search --no-floppy --fs-uuid --set=root <BTRFS-UUID>
    linux /@debian/boot/vmlinuz-<VERSION>-amd64 root=UUID=<BTRFS-UUID> rootflags=subvol=@debian rw
    initrd /@debian/boot/initrd.img-<VERSION>-amd64
}
```

Then regenerate GRUB on the host OS:

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

> Tip: You can also keep `/boot/vmlinuz-current` and `/boot/initrd.img-current` symlinks in Debian updated via a `DPkg::Post-Invoke` hook so `40_custom` doesn't need version edits on every kernel update.

---

## Graphics Firmware & Drivers (AMD & NVIDIA)

Make sure `contrib`, `non-free`, and `non-free-firmware` are enabled in `/etc/apt/sources.list` (Step 4 above) before installing.

### AMD

AMD GPUs use the open-source `amdgpu` kernel driver, which requires non-free firmware blobs:

```bash
apt install -y firmware-amd-graphics
```

> Optional (for 3D/Vulkan desktop acceleration): `apt install -y libgl1-mesa-dri mesa-vulkan-drivers`

### NVIDIA (Proprietary)

The proprietary NVIDIA driver requires kernel headers so DKMS can build the kernel module against `linux-image-amd64`:

```bash
apt install -y linux-headers-amd64 nvidia-driver
```

> **Notes:**
> * `nvidia-driver` automatically blacklists `nouveau` and updates the initramfs.
> * If you also need additional non-free firmware (e.g., for audio/network or auxiliary devices), install `firmware-misc-nonfree`.

### 32-bit Libraries (for Steam / Gaming)

Enable the `i386` multiarch architecture and update package lists:

```bash
dpkg --add-architecture i386
apt update
```

Then install the 32-bit graphics libraries matching your GPU:

* **AMD (Mesa):**
  ```bash
  apt install -y libgl1-mesa-dri:i386 mesa-vulkan-drivers:i386
  ```
* **NVIDIA (Proprietary):**
  ```bash
  apt install -y nvidia-driver-libs:i386
  ```

---

## Desktop Environment (Optional)

If you want to install a desktop environment (e.g., GNOME, KDE Plasma, Xfce) from inside the `chroot`, install and run `tasksel`:

```bash
apt install -y tasksel
tasksel
```

Select your preferred desktop environment from the interactive menu and confirm.

---

## Exit `chroot` and Unmount

When finished inside the `chroot`, exit back to the host and unmount cleanly:

```bash
exit
umount -Rl /mnt/debian
```