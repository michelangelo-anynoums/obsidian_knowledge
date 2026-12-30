# 💾 Format a USB Drive Using DiskPart

> [!important] A quick guide to formatting a USB flash drive using **DiskPart** on Windows 11.

## ⚙️ 1. Preparation

1. 🔌 Connect your USB flash drive.
2. 🛡️ Open **Command Prompt as Administrator**.
3. Type `diskpart` and press Enter.

## 🛠️ 2. DiskPart Commands

Run the following commands one by one:

```cmd
diskpart
list disk
select disk X
clean
create partition primary
format fs=fat32 quick
assign
exit
```

### 📌 Available File Systems

Choose the format that suits your needs:

| File System | Best For                       |
| ----------- | ------------------------------ |
| **FAT32**   | Maximum compatibility          |
| **exFAT**   | Large files and modern devices |
| **NTFS**    | Windows drives and large files |

To use another format, replace `fat32` in the format command with `exfat` or `ntfs`.

## ⚠️ 3. Important Warning

> [!TIP] Recommendation Use **exFAT** for general-purpose USB drives, especially when transferring large files between different operating systems.
