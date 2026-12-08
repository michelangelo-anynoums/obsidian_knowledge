# 💾 Data Recovery — Tools & Techniques

> [!abstract] Overview Data recovery is the process of retrieving deleted, lost, corrupted, or inaccessible data from storage devices such as HDDs, SSDs, USB drives, and memory cards.

> [!abstract] **Recovery tools: ** [Data Recovery Tools Video](https://www.youtube.com/watch?v=2qpdYOdCAaw)

## ⚠️ 1. First Rule: Stop Using the Disk!

When a file is deleted, the filesystem usually marks its storage space as available without immediately erasing its contents. New data can overwrite it.

**Immediately:**

- Stop downloading, installing, or copying files.
- Never install recovery software on the affected drive.
- Do not format or repair the filesystem.
- Save recovered files to a different physical disk.
- If the drive is physically failing, avoid repeated scans.

> [!danger] SSD Warning — TRIM SSDs use a command called TRIM to inform the drive which data blocks are no longer needed. The SSD may erase these blocks internally, making deleted-file recovery difficult or impossible.

---

## 🧰 2. Windows Recovery Tools

### Recuva

- Recover deleted files from HDDs, SSDs, USB drives, and memory cards.
- Supports NTFS, FAT, and exFAT.
- Provides an estimated file recovery status.

🌐 [https://www.ccleaner.com/recuva](https://www.ccleaner.com/recuva)

### Windows File Recovery

Microsoft's command-line recovery utility.

**Examples (PowerShell / Terminal):**

```powershell
# Recover PDF files from C: to E:
winfr C: E: /regular /n *.pdf

# Extensive scan for JPG files
winfr C: E: /extensive /n *.jpg
```

|Parameter|Description|
|---|---|
|`/regular`|Quick recovery for supported NTFS scenarios|
|`/extensive`|More thorough scan, including additional filesystem scenarios|
|`/n`|Filters files by name, extension, or path|

> [!warning] Source and destination must be different drives. Ideally, avoid writing anything to the affected drive.

🌐**Link:** [https://support.microsoft.com/en-us/windows/experience/backup-recovery/windows-file-recovery](https://support.microsoft.com/en-us/windows/experience/backup-recovery/windows-file-recovery)

---

## 🐧 3. Linux & Cross-Platform Recovery

### TestDisk — Partition Recovery

Designed to recover lost partitions and restore access to damaged filesystems.

**Features:**

- Recover deleted or lost partitions.
- Repair partition tables in supported situations.
- Recover files from certain filesystems.

```bash
# Install
sudo apt install testdisk

# Launch
sudo testdisk
```

### PhotoRec — File Recovery

Recovers files by identifying their internal file signatures (file carving).

**Features:**

- Recovers photos, videos, documents, and archives.
- Can work when filesystem metadata is damaged.
- Supports HDDs, USB drives, and memory cards.

```bash
# Install
sudo apt install testdisk

# Launch
sudo photorec
```

> [!warning] Limitations PhotoRec generally cannot preserve original filenames or directory structures because it reconstructs files from their contents rather than filesystem metadata.

### QPhotoRec — Graphical Recovery

A graphical interface for PhotoRec, useful when you prefer selecting disks, partitions, and file types visually.

🌐 [https://www.cgsecurity.org/](https://www.cgsecurity.org/)

---

## 🔬 4. GNU ddrescue — Failing Disks

Unlike TestDisk and PhotoRec, **ddrescue does not recover individual deleted files**.

It creates a copy (image or clone) of a storage device, prioritizing readable areas and managing read errors.

**Typical use cases:**

- HDDs with bad sectors.
- Failing USB drives.
- Damaged storage devices.
- Creating images before attempting file recovery.

### Create a disk image

```bash
# Identify connected storage devices
lsblk

# Clone a failing disk into an image
sudo ddrescue -f -n \
/dev/sdX \
/mnt/recovery/disk.img \
/mnt/recovery/disk.map
```

|Parameter|Description|
|---|---|
|`/dev/sdX`|Source disk|
|`disk.img`|Destination disk image|
|`disk.map`|Mapfile containing recovery progress|
|`-n`|Skip the scraping phase during the initial pass|

**Why is the mapfile important?**

The mapfile records which areas have been successfully copied and which remain unreadable. It allows ddrescue to resume interrupted recovery without unnecessarily repeating completed work.

> [!danger] Critical
> 
> - Verify the source device carefully with `lsblk`.
> - The destination must be on a separate, healthy disk.
> - Ensure sufficient destination capacity.
> - Never reverse the source and destination.
> - Avoid experimenting on the original failing disk.

🌐 [https://www.gnu.org/software/ddrescue/](https://www.gnu.org/software/ddrescue/)

---

## 🚀 5. SystemRescue — Bootable Recovery Environment

SystemRescue is a Linux-based bootable environment containing tools for system repair, partition management, and data recovery.

**Useful when:**

- Windows or Linux cannot boot.
- You need to access an internal drive externally.
- You need to clone a damaged disk.
- You need to recover partitions or files.

![[Pasted image 20261208163902.png|318]]

### Included tools

|Tool|Purpose|
|---|---|
|ddrescue|Clone failing disks|
|TestDisk|Recover partitions|
|PhotoRec|Recover deleted files|
|GParted|Manage partitions|
|FSArchiver|Filesystem backup|
|Rsync|Copy and synchronize files|

### Create a bootable USB

1. Download the SystemRescue ISO.
2. Open Rufus on Windows.
3. Select a USB drive.
4. Select the downloaded ISO file.
5. Create the bootable USB.
6. Restart and boot from USB.

> [!warning] USB Warning Creating bootable media normally erases the selected USB drive. Never use the USB containing the lost data.

🌐 [https://www.system-rescue.org/](https://www.system-rescue.org/)

---

## 💡 6. Important Technical Concepts

### 📀 ISO Image

An **ISO image** is a file containing an exact representation of the contents and filesystem structure of an optical disc, such as a CD or DVD.

It is commonly used to distribute operating system installers and bootable recovery environments.

**Example:** `systemrescue.iso`

You can use an ISO to:

- Create a bootable USB.
- Install an operating system.
- Start a recovery environment without booting the installed OS.

**Important:** An ISO is not the same as a disk image. An ISO represents an optical-disc-style filesystem, whereas a raw disk image can represent an entire storage device, including its partition table, boot sectors, and filesystems.

### 🖼️ Disk Image

A disk image is a file containing a sector-by-sector representation of a storage device or partition.

**Example:** `disk.img`

It can preserve:

- Partition tables.
- Filesystem metadata.
- Deleted data that has not been overwritten.
- Unallocated space.
- Other disk structures.

**Why create one?**

A disk image allows you to perform recovery attempts on a copy instead of repeatedly accessing the original drive.

> [!tip] Best Practice When dealing with a physically failing disk, create an image with ddrescue first and perform recovery attempts on that image.

### 🗂️ Filesystems

A filesystem organizes how data is stored and accessed on a disk.

|Filesystem|Common use|
|---|---|
|NTFS|Windows|
|FAT32|USB drives and older devices|
|exFAT|USB drives and SD cards|
|ext4|Linux|
|APFS|macOS|

Different recovery tools support different filesystems.

### 🧱 Sectors and Partitions

- **Sector:** A basic addressable unit of storage on a disk.
- **Partition:** A logical division of a physical storage device.
- **Partition table:** Stores information about the partitions on a disk (commonly GPT or MBR).
- **Bad sector:** A disk area that cannot be read or written reliably.

Understanding these concepts helps distinguish between file recovery, partition recovery, and physical disk recovery.

![[Pasted image 20261208163247.png|425]]
### ❤️ SMART Monitoring

**SMART** (Self-Monitoring, Analysis and Reporting Technology) monitors storage-device health indicators.

It can provide information about:

- Reallocated sectors.
- Pending sectors.
- Read errors.
- Device temperature.
- Other reliability indicators.

Linux example:

```bash
sudo apt install smartmontools

# Check device health information
sudo smartctl -a /dev/sdX
```

> [!warning] SMART information can indicate possible disk failure, but a healthy SMART report does not guarantee that a drive is healthy.

![[Pasted image 20261208163401.png|397]]

---

## 🧠 7. Which Tool Should I Use?

|Situation|Recommended tool|
|---|---|
|Recently deleted Windows files|Windows File Recovery|
|Simple Windows recovery|Recuva|
|Lost partition|TestDisk|
|Deleted files on Linux|PhotoRec|
|Damaged filesystem|TestDisk / PhotoRec|
|Failing HDD or bad sectors|GNU ddrescue|
|Unbootable Windows/Linux|SystemRescue|
|USB / SD card recovery|PhotoRec / TestDisk|

---

## 🔄 8. Recommended Recovery Workflow

```
             DATA LOSS
                 |
                 v
        STOP USING THE DISK
                 |
                 v
         Is the disk failing?
             /       \
           YES        NO
            |          |
            v          v
        ddrescue    Choose recovery
            |          tool
            v           |
       Disk Image       |
            |           |
            +-----+-----+
                  |
                  v
          TestDisk / PhotoRec
                  |
                  v
       Recover files to another disk
                  |
                  v
          Verify recovered files
```

> [!success] Golden Rule If a disk is physically failing, image it first with ddrescue. Perform recovery attempts on the image rather than repeatedly scanning the original.

---

## 🔗 9. Official Resources

- [SystemRescue](https://www.system-rescue.org/)
- [GNU ddrescue](https://www.gnu.org/software/ddrescue/)
- [TestDisk & PhotoRec](https://www.cgsecurity.org/)
- [Windows File Recovery](https://support.microsoft.com/en-us/windows/experience/backup-recovery/windows-file-recovery)
- [Recuva](https://www.ccleaner.com/recuva)

---

## 🗂️ Filesystem compatibility by program

| Program               | Supported filesystems                                                                     | Main purpose             |
| --------------------- | ----------------------------------------------------------------------------------------- | ------------------------ |
| Recuva                | NTFS, FAT12/16/32, exFAT                                                                  | Deleted file recovery    |
| Windows File Recovery | NTFS, FAT, exFAT                                                                          | Deleted file recovery    |
| TestDisk              | NTFS, FAT12/16/32, exFAT, ext2/3/4, HFS+, APFS, XFS, Btrfs, ReiserFS, UFS, ZFS and others | Partition recovery       |
| PhotoRec              | FAT, NTFS, exFAT, ext2/3/4, HFS+ and others; filesystem-independent carving               | File recovery            |
| QPhotoRec             | Same as PhotoRec                                                                          | Graphical file recovery  |
| GNU ddrescue          | Filesystem-independent                                                                    | Disk imaging and cloning |
| SystemRescue          | Depends on the included tool                                                              | Recovery environment     |
