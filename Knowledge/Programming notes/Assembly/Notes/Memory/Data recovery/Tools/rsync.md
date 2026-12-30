# 🐧 rsync — Linux File Synchronization

> [!abstract] What is rsync? `rsync` is a Linux tool for copying and synchronizing files and directories, locally or remotely through SSH.
> 
> It transfers only the differences when possible, making repeated transfers faster.

![[rsync-linux-tool-visualization.png|381]]

## ⚙️ Basic Syntax

```bash
rsync [OPTIONS] SOURCE DESTINATION
```

## 📦 Basic Examples

**1. Copy a file**

```bash
rsync file.txt /home/user/backup/
```

**2. Copy a directory**

```bash
rsync -r my_folder/ /home/user/backup/
```

**3. Copy with permissions and timestamps**

```bash
rsync -a my_folder/ /home/user/backup/
```

**4. Show transfer progress**

```bash
rsync -avhP source/ destination/
```

## 🔑 Most Useful Options

### 📦 Basic & Transfer Options

| Flag | Description                                                                     |
| ---- | ------------------------------------------------------------------------------- |
| `-a` | **Archive mode** — preserves permissions, timestamps, ownership, symlinks, etc. |
| `-r` | Recursive — copies directories and their contents.                              |
| `-R` | Relative paths — preserves the source directory structure.                      |
| `-v` | Verbose — displays detailed transfer information.                               |
| `-q` | Quiet — suppresses non-error messages.                                          |
| `-h` | Human-readable — displays sizes in KB, MB, GB.                                  |
| `-u` | Update — skips files newer on the destination.                                  |
| `-l` | Copies symbolic links as symbolic links.                                        |
| `-L` | Follows symbolic links and copies their targets.                                |
| `-H` | Preserves hard links.                                                           |
| `-p` | Preserves file permissions.                                                     |
| `-t` | Preserves modification timestamps.                                              |
| `-o` | Preserves owner (requires appropriate privileges).                              |
| `-g` | Preserves group ownership.                                                      |
| `-D` | Preserves device and special files (requires privileges).                       |

### 🚀 Performance & Progress

|Flag|Description|
|---|---|
|`-z`|Compresses data during network transfers.|
|`-P`|Combines `--progress` and `--partial`.|
|`--progress`|Displays transfer progress for individual files.|
|`--partial`|Keeps partially transferred files.|
|`--append-verify`|Continues partial files and verifies the result.|
|`--bwlimit=RATE`|Limits bandwidth (e.g. `2048` = 2 MB/s).|
|`--whole-file`|Transfers entire files instead of using delta-transfer.|
|`--inplace`|Updates destination files directly instead of creating temporary copies.|

### 🔍 Comparison & Synchronization

|Flag|Description|
|---|---|
|`-c`|Uses checksums instead of size and modification time to compare files.|
|`-n`|Dry run — previews changes without transferring files.|
|`--delete`|Deletes destination files that don't exist in the source.|
|`--delete-excluded`|Also deletes destination files matching excluded patterns.|
|`--ignore-existing`|Skips files that already exist at the destination.|
|`--existing`|Updates only files that already exist at the destination.|
|`--size-only`|Compares files using size only.|
|`--ignore-times`|Ignores modification times and transfers normally selected files.|
|`--itemize-changes`|Displays a detailed summary of each change.|

### 📁 Include & Exclude

|Flag|Description|
|---|---|
|`--exclude=PATTERN`|Excludes files or directories matching a pattern.|
|`--exclude-from=FILE`|Reads exclusion patterns from a file.|
|`--include=PATTERN`|Includes files matching a pattern.|
|`--include-from=FILE`|Reads inclusion patterns from a file.|
|`--filter=RULE`|Applies advanced inclusion and exclusion rules.|

### 💾 Special Files & Disk Images

|Flag|Description|
|---|---|
|`--sparse`|Creates sparse files when possible.|
|`--copy-links`|Follows symbolic links and copies their targets.|
|`--copy-dirlinks`|Follows symbolic links to directories.|
|`--append`|Appends data to existing partial files.|
|`--append-verify`|Appends data and verifies the completed file.|
|`--checksum`|Uses checksums to determine whether files need updating.|

### 🌐 Remote & SSH

|Flag|Description|
|---|---|
|`-e SSH`|Specifies the remote shell (e.g. SSH).|
|`-4`|Uses IPv4.|
|`-6`|Uses IPv6.|
|`--port=PORT`|Specifies the remote rsync daemon port.|
|`--timeout=SECONDS`|Sets an I/O timeout.|
|`--contimeout=SECONDS`|Sets a connection timeout for daemon connections.|

---

### ⭐ Useful Combinations

|Command|Purpose|
|---|---|
|`-avh`|Archive + verbose + readable sizes.|
|`-avhP`|Archive + progress + partial transfers.|
|`-avz`|Archive + compression.|
|`-avhn`|Preview synchronization changes.|
|`-avhc`|Archive + checksum comparison.|
|`-avh --delete`|Synchronize and remove extra destination files.|
|`-avhP --append-verify`|Continue and verify large partial transfers.|

💡 **Everyday combination:**

```bash
rsync -avhP source/ destination/
```

---

## 🔄 Local Synchronization

**Synchronize a directory:**

```bash
rsync -avh ~/Documents/ /mnt/backup/Documents/
```

**Backup your home directory:**

```bash
rsync -avhP ~/ /mnt/backup/home/
```

### ⚠️ Trailing Slash Matters!

```bash
rsync -av source/ destination/
```

Copies the contents of `source`.

```bash
rsync -av source destination/
```

> [!warning] Copies the `source` directory itself into `destination`.

---

## 🌐 Remote Synchronization (SSH)

**Upload files to a remote server:**

```bash
rsync -avz ./files/ user@server:/home/user/backup/
```

**Download files from a remote server:**

```bash
rsync -avz user@server:/home/user/files/ ./backup/
```

**Use a custom SSH port:**

```bash
rsync -avz -e "ssh -p 2222" ./files/ user@server:/backup/
```

---

## 🖼️ ISO & Disk Image Files

> [!important] `rsync` treats ISO, IMG and RAW files as ordinary files. No special configuration is needed.

**1. Copy an ISO image:**

```bash
rsync -avh ubuntu.iso /mnt/backup/
```

**2. Copy with progress:**

```bash
rsync -avhP ubuntu.iso /mnt/backup/
```

**3. Resume an interrupted transfer:**

```bash
rsync -avP ubuntu.iso /mnt/backup/
```

> [!success] Run the command again after an interruption. Rsync can reuse partially transferred data.

**4. Continue a partial transfer with verification:**

```bash
rsync -avhP --append-verify ubuntu.iso /mnt/backup/
```

**5. Synchronize an ISO directory:**

```bash
rsync -avhP ~/ISO/ /mnt/backup/ISO/
```

**6. Transfer an ISO through SSH:**

```bash
rsync -avhP ubuntu.iso user@server:/backup/
```

### 🔐 Verify Image Integrity

Calculate the SHA-256 hash of both files:

```bash
sha256sum ubuntu.iso
sha256sum /mnt/backup/ubuntu.iso
```

>[!success] If both hashes match, the files have identical contents.

---

## 🛡️ Safe Synchronization

**Preview changes without copying:**

```bash
rsync -avhn source/ destination/
```

**Synchronize and remove destination-only files:**

```bash
rsync -avh --delete source/ destination/
```

> [!warning] Be careful! `--delete` removes files from the destination that don't exist in the source.
> 
> Always perform a dry run (`-n`) first.

---

## 🚀 Useful Extra Commands

**Exclude a directory:**

```bash
rsync -av --exclude='node_modules' project/ backup/
```

**Exclude multiple patterns:**

```bash
rsync -av \
  --exclude='*.log' \
  --exclude='cache/' \
  source/ destination/
```

**Limit transfer bandwidth (2 MB/s):**

```bash
rsync -av --bwlimit=2048 source/ destination/
```

---
