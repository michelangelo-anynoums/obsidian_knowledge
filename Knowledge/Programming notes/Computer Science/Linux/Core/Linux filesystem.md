# 🐧 Linux Filesystem

> [!abstract] 🎯 Overview Linux organizes files and directories in a hierarchical tree structure. Everything starts at `/` (root).

## 🌳 Filesystem Structure

```bash
/
├── bin/      # Essential commands
├── boot/     # Boot files and kernel
├── dev/      # Devices
├── etc/      # System configuration
├── home/     # Users' personal files
├── lib/      # Essential libraries
├── media/    # Removable media
├── mnt/      # Temporary mount points
├── opt/      # Optional software
├── proc/     # Process and kernel info
├── root/     # Root user's home
├── run/      # Runtime data
├── sbin/     # System administration commands
├── tmp/      # Temporary files
├── usr/      # User applications and utilities
└── var/      # Logs and variable data
```

## 📂 Important Directories

|Directory|Purpose|
|---|---|
|`/`|Root of the filesystem|
|`/home`|Personal user files|
|`/root`|Root user's home|
|`/etc`|Configuration files|
|`/var/log`|System logs|
|`/tmp`|Temporary files|
|`/bin`|Essential commands|
|`/dev`|Device files|
|`/proc`|Process information|
|`/boot`|Bootloader and kernel files|

## 💻 Navigation Commands

```bash
pwd              # Show current directory
ls               # List files
ls -la           # List all files (including hidden)
cd /home         # Enter directory
cd ..            # Go one level up
cd ~             # Go to home directory
cd /              # Go to root
```

## 🛠️ File & Directory Commands

```bash
mkdir projects           # Create directory
touch file.txt           # Create empty file
cp file.txt backup.txt   # Copy file
mv file.txt docs/        # Move file
rm file.txt              # Delete file
rmdir projects           # Remove empty directory
rm -r projects           # Remove directory recursively
```

## 🔍 Finding Files

```bash
find /home -name "*.txt"     # Find text files
which python3                # Locate executable
locate notes.txt             # Search indexed files
```

## 🔐 Permissions

Linux permissions are divided into three groups:

- 👤 `u` — Owner
- 👥 `g` — Group
- 🌍 `o` — Others

```bash
ls -l
```

Example:

```
-rwxr-xr--
```

|Permission|Meaning|
|---|---|
|`r`|Read (4)|
|`w`|Write (2)|
|`x`|Execute (1)|

```bash
chmod 755 script.sh     # Set permissions
chmod +x script.sh      # Add execute permission
chown user file.txt     # Change owner
```

## 💽 Disks & Mounting

Linux accesses storage devices through mount points.

```bash
lsblk              # List storage devices
df -h              # Show disk space
du -sh /home       # Directory size
mount              # Show mounted filesystems
```

## 🧠 Key Concepts

- `/` = Filesystem root.
- `/home` = Personal user directories.
- `/etc` = Configuration.
- `/var` = Logs and changing data.
- `/dev` = Hardware device files.
- Everything is represented as a file, including many system resources.
- Linux paths use `/`, not `\`.

## 🎥 References

- ![Linux Filesystem](https://youtu.be/qvjRcZcW8CY)

---

> 💡 **Remember:** The Linux filesystem is a tree. Start at `/`, navigate through directories, and use commands to manage files and permissions.


