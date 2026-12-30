# 💽 Linux — Mounting, Unmounting & Powering Off Disks

> [!abstract] Overview Linux requires storage devices to be mounted before accessing their contents. Always unmount a device before disconnecting it.

---

## 🔎 1. Identify Disks

### `lsblk` — List Block Devices

Displays disks, partitions and mount points.

```bash
lsblk
lsblk -f
lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS
lsblk -p
```

|Option|Description|
|---|---|
|`-f`|Displays filesystem type, UUID and labels.|
|`-o`|Selects which columns to display.|
|`-p`|Displays full device paths, e.g. `/dev/sdb1`.|
|`-a`|Displays all devices, including empty ones.|
### `fdisk` — List Disk Partitions

```bash
sudo fdisk -l
```

|Option|Description|
|---|---|
|`-l`|Lists available disks and their partition tables.|

### `df` — Check Mounted Disks

```bash
df -h
df -T
df -Th
```

|Option|Description|
|---|---|
|`-h`|Human-readable sizes (MB, GB, TB).|
|`-T`|Displays filesystem type.|
|`-a`|Includes pseudo and inaccessible filesystems.|

---

## 📂 2. Mount a Disk

### `mkdir` — Create Mount Point

```bash
sudo mkdir -p /mnt/usb
```

|Option|Description|
|---|---|
|`-p`|Creates parent directories if necessary. Does not report an error if the directory already exists.|
|`-v`|Displays a message for each created directory.|

### `mount` — Mount Device

```bash
sudo mount /dev/sdb1 /mnt/usb
```

Mounts partition `/dev/sdb1` at `/mnt/usb`.

**Useful options:**

|Option|Description|
|---|---|
|`-t`|Specifies filesystem type (ext4, ntfs, vfat, etc.).|
|`-o`|Specifies mount options.|
|`-r`|Mounts filesystem as read-only.|
|`-v`|Displays additional information.|
|`-a`|Mounts all filesystems listed in `/etc/fstab`, except those marked `noauto`.|

**Examples:**

```bash
sudo mount -t ext4 /dev/sdb1 /mnt/usb
```

Mounts using the ext4 filesystem.

```bash
sudo mount -o ro /dev/sdb1 /mnt/usb
```

Mounts the filesystem in read-only mode.

```bash
sudo mount -o rw /dev/sdb1 /mnt/usb
```

Mounts the filesystem in read/write mode.

```bash
mount -a
```

Mounts eligible filesystems configured in `/etc/fstab`.

> [!info] Mount options
> 
> - `ro` → Read-only.
> - `rw` → Read and write.
> - `noexec` → Prevents execution of programs from the filesystem.
> - `nosuid` → Ignores set-user-ID and set-group-ID permission bits.
> - `nodev` → Does not interpret device files on the filesystem.

**Check mounted devices:**

```bash
lsblk -f
df -h
findmnt
```

---

## 🔌 3. Unmount a Disk

### `umount` — Safely Unmount

```bash
sudo umount /mnt/usb
```

Or:

```bash
sudo umount /dev/sdb1
```

**Useful options:**

|Option|Description|
|---|---|
|`-f`|Force unmount (mainly useful for unreachable network filesystems; not a general solution for busy local disks).|
|`-l`|Lazy unmount: detaches filesystem now and cleans up references later.|
|`-v`|Displays additional information.|
|`-a`|Unmounts all eligible filesystems listed in `/etc/mtab`, except protected ones.|
|`-R`|Recursively unmounts nested mount points.|

**Check:**

```bash
lsblk
findmnt /mnt/usb
```

If the filesystem is successfully unmounted, `findmnt` should return no matching mount.

---

## ⚠️ 4. Device Is Busy?

Example error:

```bash
umount: /mnt/usb: target is busy.
```

Linux cannot unmount the filesystem because something is still using it.

### `lsof` — List Open Files

```bash
sudo lsof +f -- /mnt/usb
```

|Option / Argument|Description|
|---|---|
|`-f`|Selects file-related options.|
|`+f`|Enables filesystem selection mode.|
|`--`|Ends option processing; following text is treated as an argument.|
|`/mnt/usb`|Filesystem to inspect.|

Shows processes with open files on the mounted filesystem.

### `fuser` — Identify Processes

```bash
sudo fuser -vm /mnt/usb
```

|Option|Description|
|---|---|
|`-v`|Verbose output with process details.|
|`-m`|Lists processes accessing the specified mounted filesystem.|

### Resolve the Problem

1. Close applications using the disk.
2. Close file manager windows.
3. Leave the mounted directory:

```bash
cd ~
```

4. Check again:

```bash
sudo fuser -vm /mnt/usb
```

5. Retry:

```bash
sudo umount /mnt/usb
```

### `umount -l` — Lazy Unmount

```bash
sudo umount -l /mnt/usb
```

Detaches the filesystem immediately from the directory tree but delays cleanup until outstanding references disappear.

> [!warning] Be careful Lazy unmount does not guarantee that pending writes are complete. Do not use it as a shortcut for safely removing USB drives.

---

## ⏏️ 5. Power Off a Disk

### `udisksctl` — Manage Storage Devices

Powers off a removable disk after its filesystems have been safely unmounted.

```bash
udisksctl power-off -b /dev/sdb
```

|Option / Argument|Description|
|---|---|
|`power-off`|Requests the device to power off.|
|`-b`|Specifies the block device to operate on.|
|`/dev/sdb`|Whole physical disk, not an individual partition.|

**Example:**

```bash
# Identify disk
lsblk

# Unmount partition
sudo umount /mnt/usb

# Power off whole disk
udisksctl power-off -b /dev/sdb
```

Expected successful output:

```bash
Powered off /dev/sdb.
```

Afterward, disconnect the device.

> [!warning] Important Make sure all partitions belonging to the disk are unmounted before powering it off. Never disconnect a disk while data is being written.

---

## 🔧 6. Useful Additional Commands

### `findmnt` — Display Mounted Filesystems

```bash
findmnt
findmnt /mnt/usb
findmnt -t ext4
```

|Option|Description|
|---|---|
|`-t`|Filters by filesystem type.|
|`-S`|Filters by source device.|
|`-T`|Finds the filesystem containing a specified path.|

### `sync` — Flush Pending Writes

```bash
sync
```

Requests that pending filesystem changes are written to storage.

Useful before safely removing removable media.

### `blkid` — Display Filesystem Information

```bash
sudo blkid
sudo blkid /dev/sdb1
```

|Option|Description|
|---|---|
|`-o`|Selects output format.|
|`-s`|Displays a specific tag, such as UUID or TYPE.|

Example:

```bash
sudo blkid -s UUID -s TYPE /dev/sdb1
```

Displays the filesystem UUID and type.

---

## 📋 7. Quick Command Reference

|Command|Purpose|
|---|---|
|`lsblk -f`|List disks and filesystem information.|
|`fdisk -l`|Display disk partition tables.|
|`df -h`|Show available disk space.|
|`mkdir -p`|Create mount point directories.|
|`mount`|Mount a filesystem.|
|`mount -o ro`|Mount read-only.|
|`mount -a`|Mount eligible `/etc/fstab` entries.|
|`umount`|Unmount a filesystem.|
|`umount -l`|Lazy unmount.|
|`lsof`|Find open files and processes.|
|`fuser -vm`|Identify processes using a filesystem.|
|`findmnt`|Display mounted filesystems.|
|`blkid`|Display filesystem UUID and type.|
|`sync`|Flush pending writes.|
|`udisksctl power-off`|Power off a removable disk.|

---

> [!success] Remember — Safe Removal Sequence
> 
> 
> ```bash
> # 1. Identify the disk
> lsblk -f
> 
> # 2. Create mount point
> sudo mkdir -p /mnt/usb
> 
> # 3. Mount partition
> sudo mount /dev/sdb1 /mnt/usb
> 
> # 4. Use the disk
> ls -lah /mnt/usb
> 
> # 5. Leave mount directory
> cd ~
> 
> # 6. Flush pending writes
> sync
> 
> # 7. Unmount
> sudo umount /mnt/usb
> 
> # 8. Power off physical disk
> udisksctl power-off -b /dev/sdb
> ```
> 
> **💡 Mount → Use → Sync → Unmount → Power Off → Disconnect.**