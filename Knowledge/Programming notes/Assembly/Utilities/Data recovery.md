# 💾 Data Recovery — Free Tools & Techniques

## 1. ⚠️ First Rule: Stop Writing to the Disk!

> [!warning] When files are deleted, the filesystem usually marks their space as available rather than immediately erasing their contents.
New data can overwrite that space.

**Immediately:**

- Stop downloading, installing or copying files.
- Don't install recovery software on the affected drive.
- Don't format or repair the drive.
- Save recovered files to another disk.

💡 **SSD warning:** TRIM may permanently clear deleted data, making recovery much harder or impossible.

---

## 2. 🪟 Windows Recovery Tools

### Recuva

- HDD, SSD, USB and memory cards.
- NTFS, FAT and exFAT.
- File recovery probability indicator.

**Website:** https://www.ccleaner.com/recuva

### Windows File Recovery

Install from Microsoft Store.

```powershell
# Recover deleted PDF files from C: to E:
winfr C: E: /regular /n *.pdf

# Extensive scan
winfr C: E: /extensive /n *.jpg
```

- `/regular` → Recently deleted NTFS files.
- `/extensive` → More thorough recovery.
- Source and destination must be different drives.

**Website:** [https://support.microsoft.com/en-us/windows/experience/backup-recovery/windows-file-recovery](https://support.microsoft.com/en-us/windows/experience/backup-recovery/windows-file-recovery)

---

## 3. 🐧 Linux & Cross-Platform Tools

### TestDisk

- Partition recovery.
- Filesystem repair capabilities.
- File undelete on supported filesystems.

```bash
# Install
sudo apt install testdisk

# Start
sudo testdisk
```

Useful for NTFS, FAT, exFAT and Linux filesystems.

### PhotoRec

- Photos, videos, documents and archives.
- Works with damaged filesystems.
- Supports HDD, USB and memory cards.


```bash
# Install
sudo apt install testdisk

# Launch
sudo photorec
```

⚠️ Limitations:

- Original filenames are generally lost.
- Original folder structure is not preserved.

### QPhotoRec

Useful when you prefer selecting disks, partitions and file types visually.

**Website:** https://www.cgsecurity.org/

---

## 4. 🔬 GNU ddrescue — Damaged Disks

> [!warning] Unlike PhotoRec, ddrescue does not search for individual deleted files.
It copies entire disks or partitions, prioritizing readable areas and handling read errors.

**Typical use cases:**

- HDD with bad sectors.
- Failing USB drives.
- Damaged storage devices.
- Creating disk images before recovery.

### Example: Clone a failing disk


```bash
# Identify connected disks
lsblk

# Create a disk image
sudo ddrescue -f -n \
/dev/sdX \
/mnt/recovery/disk.img \
/mnt/recovery/disk.map
```

**Parameters:**

|Parameter|Meaning|
|---|---|
|`/dev/sdX`|Source disk|
|`disk.img`|Destination image|
|`disk.map`|Recovery progress map|
|`-n`|Skip the scraping phase|

The map file allows recovery to resume later.

> [!danger] Critical: Replace `/dev/sdX` with the correct source device. The destination must be on a separate healthy disk with sufficient space. Never reverse source and destination.

**Website:** [https://www.gnu.org/software/ddrescue/](https://www.gnu.org/software/ddrescue/)

---

## 5. 🚀 SystemRescue — Bootable USB

Ideal when:

- Windows won't boot.
- Linux won't boot.
- You need to recover files from an internal drive.
- You need to clone a damaged disk.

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
3. Select the USB drive.
4. Select the ISO.
5. Create the bootable USB.
6. Restart and boot from USB.

⚠️ Creating boot media erases the selected USB stick. Use a separate USB from the one containing lost data.

**Website:** [https://www.system-rescue.org/](https://www.system-rescue.org/)

---

## 6. 🧠 Which Tool Should I Use?

| Situation                      | Recommended tool      |
| ------------------------------ | --------------------- |
| Deleted files from Recycle Bin | Windows File Recovery |
| Simple Windows recovery        | Recuva                |
| Lost Linux files               | TestDisk / PhotoRec   |
| Lost partition                 | TestDisk              |
| Damaged filesystem             | PhotoRec              |
| Failing HDD / bad sectors      | GNU ddrescue          |
| Unbootable Windows/Linux       | SystemRescue          |
| USB / SD card recovery         | PhotoRec / TestDisk   |

## 7. 🔗 Recommended Recovery Workflow

```
       DATA LOSS
           |
           v
    Stop using the disk
           |
           v
    Is the disk failing?
       /         \
     YES          NO
      |            |
      v            v
  SystemRescue   Choose recovery
      |           software
      v            |
   ddrescue        |
      |            |
      v            |
   Disk Image      |
      |            |
      +------┬-----+
             |
             v
      TestDisk / PhotoRec
             |
             v
      Recover to another disk
```

**Golden rule:** When a disk is physically failing, image it first with ddrescue. Perform recovery attempts on the image rather than repeatedly scanning the original.

---

## 📚 Official Resources

- [SystemRescue](https://www.system-rescue.org/)
- [GNU ddrescue](https://www.gnu.org/software/ddrescue/)
- TestDisk & PhotoRec
- [Windows File Recovery](https://support.microsoft.com/en-us/windows/experience/backup-recovery/windows-file-recovery)
- Recuva

**Remember:** Deleted files, lost partitions and physically damaged disks are three different recovery problems. Choose the tool according to the problem.

