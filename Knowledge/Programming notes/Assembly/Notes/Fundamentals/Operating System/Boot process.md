# 🚀 Linux Boot Process — From Firmware to Kernel

> [!abstract] 💡 Concept The boot process is the sequence of operations that transforms a powered-off computer into a running operating system.
> 
> Firmware initializes the hardware, a bootloader loads the Linux kernel, and the kernel initializes the operating system.

## 1. 🧩 The Big Picture

```
POWER ON
   │
   ▼
BIOS / UEFI (Firmware)
   │
   ▼
Hardware Initialization (POST)
   │
   ▼
Boot Device Selection
   │
   ▼
Bootloader (GRUB / systemd-boot)
   │
   ▼
Linux Kernel (vmlinuz)
   │
   ▼
initramfs
   │
   ▼
Root Filesystem
   │
   ▼
systemd (PID 1)
   │
   ▼
System Services
   │
   ▼
Login / Desktop
```

There are two main firmware boot architectures: **Legacy BIOS** and **UEFI**.

---

## 2. ⚙️ BIOS — Basic Input/Output System

> [!important] BIOS is traditional motherboard firmware stored in non-volatile memory (usually flash memory).

When the computer powers on:

1. CPU begins execution from its predefined reset state.
2. Firmware starts executing.
3. BIOS initializes essential hardware.
4. POST checks basic hardware functionality.
5. BIOS selects a bootable storage device.
6. BIOS loads the initial bootloader code.

### Legacy BIOS boot

Traditional BIOS uses the MBR (Master Boot Record).

```
SSD / HDD
┌─────────────────────────────┐
│ MBR (First 512 bytes)       │
│                             │
│ Bootloader initial code     │
│ Partition table             │
│ Boot signature              │
├─────────────────────────────┤
│ Other disk partitions       │
│                             │
│ Linux filesystem            │
└─────────────────────────────┘
```

The MBR contains:

- Bootloader initial code (446 bytes).
- Partition table (64 bytes).
- Boot signature (2 bytes).

### How does BIOS load the bootloader?


```
BIOS
 │
 ▼
Select boot disk
 │
 ▼
Read first sector (MBR)
 │
 ▼
Load MBR into RAM
 │
 ▼
Execute bootloader code
 │
 ▼
Load remaining bootloader stages
```

The MBR code is very small, so bootloaders such as GRUB use additional stages to load the complete bootloader.

---

## 3. 🆕 UEFI — Unified Extensible Firmware Interface

> [!important] UEFI is the modern replacement for traditional BIOS boot architecture.
It provides a more flexible environment for initializing hardware and loading operating systems.

Unlike Legacy BIOS, UEFI understands:

- GPT partition tables.
- EFI executable files.
- EFI System Partition (ESP).
- Boot entries stored in firmware variables.
- Secure Boot.

### UEFI boot process


```
Power On
   │
   ▼
UEFI Firmware
   │
   ▼
Hardware Initialization
   │
   ▼
Read Boot Entries (NVRAM)
   │
   ▼
Find EFI System Partition
   │
   ▼
Load EFI Executable
   │
   ▼
Bootloader Starts
```

UEFI can directly load executable files in PE/COFF format.

For Linux, a common example is GRUB:

```
EFI/ubuntu/grubx64.efi
```

The firmware loads this executable into memory and transfers execution to it.

---

## 4. 💾 What Is the EFI System Partition (ESP)?

> [!abstract] The ESP is a special partition on a storage device used by UEFI to store boot-related files.
It is normally formatted as FAT32.

> [!warning] **Important:** The ESP is not the kernel itself, nor is it the firmware. It is a filesystem containing EFI boot applications and related files.

Example disk layout:


```
SSD
│
├── Partition 1: EFI System Partition
│     └── FAT32
│
├── Partition 2: Linux Root
│     └── ext4
│
└── Partition 3: Swap (optional)
```

Example ESP contents:

```
/boot/efi/
│
└── EFI/
    │
    ├── BOOT/
    │   └── BOOTX64.EFI
    │
    └── ubuntu/
        ├── shimx64.efi
        ├── grubx64.efi
        └── grub.cfg
```

Typical responsibilities:

- `BOOTX64.EFI` → Default x86-64 UEFI boot application.
- `shimx64.efi` → Secure Boot-compatible first-stage loader in many Linux distributions.
- `grubx64.efi` → GRUB EFI bootloader.

Actual layouts vary between distributions and installations.

### Where is the ESP mounted in Linux?

```bash
findmnt /boot/efi
```

Or:

```bash
lsblk -f
```

You can identify the EFI partition by its FAT filesystem and EFI System Partition type.

---

## 5. 🐧 Where Is the Linux Kernel?

This is an important distinction:

> [!warning] **The Linux kernel is not the EFI firmware and is not necessarily stored in the ESP.**
In a typical Linux installation, the kernel is stored in the `/boot` directory.

Example:

```
/boot/
│
├── vmlinuz-6.x.x
├── initrd.img-6.x.x
├── config-6.x.x
└── System.map-6.x.x
```

What are these files?

|File|Purpose|
|---|---|
|`vmlinuz`|Compressed Linux kernel image|
|`initrd.img`|Initial RAM filesystem image|
|`config`|Kernel configuration|
|`System.map`|Kernel symbol information|

> [!important] The kernel image is loaded into RAM by the bootloader.
The initial RAM filesystem is also loaded into RAM.

**Note:** Some distributions use unified kernel images (UKIs), which combine the kernel, initramfs and other boot information into a single EFI executable.

### What about an ISO?

An ISO file is different!

```
ubuntu.iso
```

An ISO is a disk image used to distribute installation or live environments.

It typically contains:

- Bootloader files.
- Linux kernel.
- initramfs.
- Root filesystem or installation environment.

After installing Linux, the kernel is normally stored separately on the installed system. The installation ISO is no longer needed for ordinary booting.

---

## 6. 🚀 What Is a Bootloader?

> [!warning] A bootloader is a program responsible for loading the operating system kernel.

Examples:

- GRUB2
- systemd-boot
- rEFInd

Its responsibilities include:

1. Finding the kernel image.
2. Finding the initramfs image.
3. Reading boot configuration.
4. Passing kernel parameters.
5. Loading the kernel and initramfs into memory.
6. Transferring execution to the kernel.

Example GRUB configuration:

```bash
menuentry 'Linux' {
    linux /boot/vmlinuz-6.x.x root=UUID=xxxx ro
    initrd /boot/initrd.img-6.x.x
}
```

The exact paths depend on the filesystem layout and distribution.

### Kernel parameters

Example:

```
root=UUID=xxxx
ro
quiet
```

- `root=` → Identifies the root filesystem.
- `ro` → Initially mounts root read-only.
- `quiet` → Reduces boot messages.

---

## 7. 🧠 How Does Everything Get Loaded into RAM?

This is where everything comes together.

> [!important] The firmware and bootloader do not simply execute files from disk without preparation.
They load the necessary executable code and data into memory.

### UEFI example

```
SSD
 │
 ▼
UEFI reads EFI executable
 │
 ▼
Loads GRUB into RAM
 │
 ▼
GRUB executes
 │
 ▼
GRUB reads kernel from /boot
 │
 ├── Loads kernel into RAM
 │
 └── Loads initramfs into RAM
          │
          ▼
    Transfers control
       to kernel
```

The kernel then initializes its own memory management and continues the boot process.

> [!warning] **Important:** UEFI firmware does not normally load the Linux kernel directly when GRUB is used. It loads GRUB, and GRUB loads the kernel.

---

## 8. 🔧 initramfs — The Temporary Root Filesystem

> [!question] Why does Linux need initramfs?
Imagine the real root filesystem is stored on an NVMe drive that requires a driver or special storage configuration.

> [!warning] The kernel needs that functionality before it can mount the real root filesystem.

That's why initramfs exists.

```
GRUB
 │
 ├── Linux Kernel
 │
 └── initramfs
       │
       ▼
Kernel starts
       │
       ▼
Initial RAM filesystem
       │
       ├── Load required modules
       ├── Initialize storage
       ├── Unlock encrypted disks (if needed)
       └── Locate root filesystem
                │
                ▼
        Mount real root
                │
                ▼
          Start systemd
```

> [!abstract] The initramfs is a temporary filesystem loaded into RAM.
It provides the tools and modules required to access the actual root filesystem.

---

## 9. ⚡ Kernel Takes Control

> [!important] After the bootloader transfers execution, the Linux kernel takes control of the machine.

It initializes:

- CPU and memory management.
- Interrupt handling.
- Scheduler.
- Kernel subsystems.
- Device drivers.
- Filesystem support.

Eventually, it mounts the real root filesystem and starts the first userspace process:

```bash
/sbin/init
```

On most modern distributions:

```bash
systemd
```

Its process ID:

```
PID = 1
```

Systemd starts services, manages devices and prepares the environment for users.

---

## 10. 🔍 Useful Linux Commands

Inspect the boot architecture:

```bash
# Check if Linux booted using UEFI
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS
```

Inspect partitions:

```bash
lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINTS
```

Inspect the ESP:

```bash
findmnt /boot/efi
```

Inspect kernel version:

```bash
uname -r
```

Find kernel and initramfs files:

```bash
ls -lh /boot/
```

Inspect kernel parameters:

```bash
cat /proc/cmdline
```

Inspect UEFI boot entries:

```bash
sudo efibootmgr -v
```

Inspect boot messages:

```bash
dmesg
```

---

## 🎯 Complete UEFI Boot Sequence

```
1. POWER ON
      │
      ▼
2. CPU RESET
      │
      ▼
3. UEFI FIRMWARE EXECUTION
      │
      ▼
4. POST / HARDWARE INITIALIZATION
      │
      ▼
5. UEFI BOOT MANAGER
      │
      ▼
6. NVRAM BOOT ENTRY SELECTION
      │
      ▼
7. EFI SYSTEM PARTITION (ESP)
      │
      ▼
8. EFI BOOTLOADER (GRUB)
      │
      ▼
9. LOAD KERNEL (vmlinuz)
      │
      ▼
10. LOAD initramfs INTO RAM
      │
      ▼
11. KERNEL INITIALIZATION
      │
      ▼
12. MOUNT REAL ROOT FILESYSTEM
      │
      ▼
13. START systemd (PID 1)
      │
      ▼
14. START SYSTEM SERVICES
      │
      ▼
15. LOGIN / DESKTOP / APPLICATIONS
```

> [!success] 🧠 The Most Important Thing to Remember
> 
> - **BIOS/UEFI:** Firmware that initializes hardware and starts the boot process.
> - **ESP:** A FAT filesystem partition containing UEFI boot applications.
> - **Bootloader:** Loads the operating system kernel.
> - **Kernel:** The core of Linux, responsible for managing hardware and system resources.
> - **initramfs:** Temporary filesystem used during early kernel initialization.
> - **systemd:** First userspace process, responsible for starting and managing system services.
> 
> **The chain is: Firmware → Bootloader → Kernel → initramfs → Root filesystem → systemd → Userspace.**