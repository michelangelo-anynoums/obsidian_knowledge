# 🛠️ ddrescue — Data Recovery in Linux

> [!abstract] What is ddrescue? `ddrescue` is a Linux tool used to recover data from damaged disks, failing drives, and corrupted storage devices.
> 
> It copies readable data first and keeps track of problematic areas so recovery can be resumed later.

![[ddrescueview-linux-tool-visualization.png|438]]
## 📦 Installation

**Debian / Ubuntu**

```bash
sudo apt install gddrescue
```

**Arch Linux**

```bash
sudo pacman -S ddrescue
```

**Fedora**

```bash
sudo dnf install ddrescue
```

## 🔍 Basic Syntax

```bash
ddrescue [options] INPUT OUTPUT MAPFILE
```

- `INPUT` → Damaged disk or image.
- `OUTPUT` → Destination image or disk.
- `MAPFILE` → Log file tracking recovered data.

## 🚀 Basic Examples

### 1️⃣ Recover an entire disk

```bash
sudo ddrescue /dev/sdb disk.img recovery.log
```

> [!warning] Creates an image of `/dev/sdb` and records recovery progress.

### 2️⃣ Retry damaged sectors

```bash
sudo ddrescue -d -r3 /dev/sdb disk.img recovery.log
```

- `-d` → Direct disk access.
- `-r3` → Retry bad sectors up to 3 times.

### 3️⃣ Fast initial recovery

```bash
sudo ddrescue -n /dev/sdb disk.img recovery.log
```

Copies easily readable data without retrying problematic areas.

### 4️⃣ Resume interrupted recovery

```bash
sudo ddrescue -d -r3 /dev/sdb disk.img recovery.log
```

Uses the same mapfile to continue where the previous recovery stopped.

### 5️⃣ Recover a specific partition

```bash
sudo ddrescue /dev/sdb1 partition.img partition.log
```

> [!danger] Recovers only `/dev/sdb1`.

## ⚙️ Useful Options

|Option|Description|
|---|---|
|`-f`|Force overwrite of output|
|`-n`|Skip scraping phase|
|`-d`|Use direct disk access|
|`-r3`|Retry bad areas 3 times|
|`-R`|Reverse direction|
|`-v`|Verbose output|

## 📊 Check Recovery Progress

```bash
ddrescuelog -t recovery.log
```

> [!success] Displays recovery statistics from the mapfile.

## 💡 Typical Recovery Workflow

**Step 1 — Initial recovery**

```bash
sudo ddrescue -n /dev/sdb disk.img recovery.log
```

**Step 2 — Retry problematic sectors**

```bash
sudo ddrescue -d -r3 /dev/sdb disk.img recovery.log
```

**Step 3 — Check results**

```bash
ddrescuelog -t recovery.log
```

> [!tip] ⭐ Golden Rule Use `ddrescue` to create an image first. Perform file recovery and filesystem repairs on the image, not on the original damaged disk.
