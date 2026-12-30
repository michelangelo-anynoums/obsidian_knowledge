
> [!abstract] **How Does Linux Boot Process Work?** ![Explained!](https://youtu.be/XpFsMB6FoOs)

> [!important] **Linux boot process Explained** ![Explained!](https://youtu.be/lLg0dp9Pic8)

# 🚀 Linux Boot Process — From Firmware to Kernel

> [!abstract] 💡 Concept The boot process is the sequence of steps that starts a computer and loads the operating system.
> 
> Firmware initializes the hardware, the bootloader loads the Linux kernel, and the kernel starts the operating system.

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
Linux Kernel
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

There are two main firmware architectures:

- **Legacy BIOS:** Traditional boot architecture.
- **UEFI:** Modern boot architecture.

---

## 2. ⚙️ BIOS — Basic Input/Output System

> [!important] What is BIOS? BIOS is traditional motherboard firmware responsible for initializing hardware and starting the operating system.

When the computer powers on:

1. CPU starts executing firmware instructions.
2. BIOS initializes essential hardware.
3. POST checks basic hardware functionality.
4. BIOS selects a bootable device.
5. BIOS loads the initial bootloader code into memory.
6. Execution is transferred to the bootloader.

### Legacy BIOS boot

Traditional BIOS uses the MBR (Master Boot Record).

The MBR is located in the first sector of the disk.

```
SSD / HDD
┌─────────────────────────────┐
│ MBR                         │
│                             │
│ Bootloader code             │
│ Partition table             │
│ Boot signature              │
├─────────────────────────────┤
│ Other disk partitions       │
│                             │
└─────────────────────────────┘
```

The MBR contains:

|Component|Size|
|---|---|
|Bootloader code|446 bytes|
|Partition table|64 bytes|
|Boot signature|2 bytes|

Because the MBR has limited space, bootloaders such as GRUB use additional stages to load the complete bootloader.

---

## 3. 🆕 UEFI — Unified Extensible Firmware Interface

> [!important] What is UEFI? UEFI is the modern replacement for traditional BIOS.
> 
> It initializes hardware and loads EFI applications to start an operating system.

UEFI supports:

- GPT partition tables.
- EFI executable files.
- EFI System Partition (ESP).
- Boot entries stored in NVRAM.
- Secure Boot.

### How does UEFI boot Linux?

```
POWER ON
   │
   ▼
UEFI FIRMWARE
   │
   ▼
Hardware Initialization
   │
   ▼
Read Boot Entries (NVRAM)
   │
   ▼
Select Boot Device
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

For example, UEFI might load:

```
EFI/ubuntu/grubx64.efi
```

This is the GRUB EFI bootloader.

> [!important] Remember UEFI is the firmware. GRUB is the bootloader. They are two different components.

---

## 4. 💾 EFI System Partition (ESP)

> [!abstract] What is the ESP? The EFI System Partition (ESP) is a special disk partition that stores boot-related files, especially EFI boot applications.
> 
> It is normally formatted using FAT32 so UEFI firmware can read it.

### Why do we need it?

> [!important] UEFI needs to access the bootloader before Linux starts.
However, UEFI cannot normally read Linux filesystems such as ext4.
The ESP solves this problem by providing a FAT32 partition that UEFI understands.

### Example disk layout

```
SSD
│
├── Partition 1: EFI System Partition
│     └── FAT32
│
├── Partition 2: Linux Root
│     └── ext4
│
└── Partition 3: Swap (Optional)
```

### What is stored inside the ESP?

Example:

```
EFI System Partition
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

|File|Purpose|
|---|---|
|`BOOTX64.EFI`|Default fallback boot application for x86-64|
|`shimx64.efi`|Secure Boot-compatible loader used by many distributions|
|`grubx64.efi`|GRUB EFI bootloader|
|`grub.cfg`|Boot configuration, depending on the distribution|

> [!warning] Important The ESP is not the Linux kernel or the operating system.
> 
> It is simply a partition containing files needed to start the operating system.

---

## 5. 🚀 What Is a Bootloader?

> [!abstract] Definition A bootloader is a program responsible for loading the operating system kernel into RAM and transferring control to it.

Examples:

- GRUB2
- systemd-boot
- rEFInd

### What does a bootloader do?

1. Reads boot configuration.
2. Identifies the Linux kernel.
3. Finds the initramfs.
4. Loads the kernel into RAM.
5. Loads initramfs into RAM.
6. Passes kernel parameters.
7. Transfers execution to the kernel.

### Why do we need it?

> [!abstract] UEFI knows how to execute EFI applications, but it does not normally manage the complete Linux boot process.
The bootloader understands which kernel to load and how to prepare it.

For example, GRUB can display a menu allowing users to select different Linux kernel versions or operating systems.

```
GNU GRUB
──────────────────────
Ubuntu Linux
Advanced Options
Memory Test
Firmware Setup
```

> [!important] Remember UEFI loads the bootloader. The bootloader loads the Linux kernel.

---

## 6. 🔗 How Do UEFI, ESP and Bootloader Work Together?

Although they work together, they have different responsibilities.

|Component|Responsibility|
|---|---|
|UEFI|Initializes hardware and loads an EFI application|
|ESP|Stores EFI boot applications|
|Bootloader|Loads the Linux kernel and initramfs|
|Kernel|Initializes and manages the operating system|

### Step-by-step process

**1. UEFI starts**

The firmware initializes hardware and performs startup checks.

**2. UEFI reads boot entries**

It reads boot information stored in NVRAM to identify which boot application should start.

**3. UEFI accesses the ESP**

It locates the EFI System Partition containing the bootloader.

**4. UEFI loads the bootloader**

It reads the EFI executable, such as GRUB, and loads it into RAM.

**5. Bootloader starts**

GRUB reads its configuration and identifies the Linux kernel and initramfs.

**6. Bootloader loads Linux**

It loads the kernel and initramfs into RAM.

**7. Kernel takes control**

The bootloader transfers execution to the Linux kernel.

### Complete diagram

```
       UEFI FIRMWARE
              │
              ▼
       READ NVRAM ENTRIES
              │
              ▼
         LOCATE ESP
              │
              ▼
       LOAD BOOTLOADER
              │
              ▼
        GRUB STARTS
              │
              ▼
       READ CONFIGURATION
              │
              ▼
       LOAD LINUX KERNEL
              │
              ▼
       LOAD initramfs
              │
              ▼
       TRANSFER CONTROL
              │
              ▼
         LINUX KERNEL
```

> [!success] The key relationship
> 
> - UEFI executes the bootloader.
> - ESP stores the bootloader.
> - Bootloader loads the kernel.

---

## 7. 🐧 Where Is the Linux Kernel Stored?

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

|File|Purpose|
|---|---|
|`vmlinuz`|Linux kernel image|
|`initrd.img`|Initial RAM filesystem|
|`config`|Kernel configuration|
|`System.map`|Kernel symbol information|

The bootloader loads the kernel and initramfs into RAM before transferring control to the kernel.

> [!warning] Important The kernel is not necessarily stored on the ESP.
> 
> In traditional installations, the ESP contains the bootloader, while the kernel is stored separately in `/boot`.
> 
> Some systems use Unified Kernel Images (UKIs), which combine the kernel and initramfs into a single EFI executable stored on the ESP.

---

## 8. 🔧 initramfs — Temporary Root Filesystem

> [!abstract] What is initramfs? initramfs is a temporary filesystem loaded into RAM during boot.
> 
> It contains the drivers and tools needed to prepare the system and access the real root filesystem.

### Why do we need it?

Imagine the Linux root filesystem is stored on an NVMe drive that requires additional drivers.

The kernel needs those drivers before it can access the root filesystem.

initramfs provides the necessary functionality.

### What does initramfs do?

- Loads required drivers.
- Initializes storage devices.
- Unlocks encrypted disks (if needed).
- Prepares the root filesystem.
- Helps locate and mount the real root filesystem.

### Boot process

```
       BOOTLOADER
            │
            ▼
     LOAD KERNEL
            │
            ▼
     LOAD initramfs
            │
            ▼
      KERNEL STARTS
            │
            ▼
    INITIAL RAM FILESYSTEM
            │
            ▼
     LOAD REQUIRED DRIVERS
            │
            ▼
     LOCATE REAL ROOT
            │
            ▼
     MOUNT ROOT FILESYSTEM
            │
            ▼
       START systemd
```

> [!important] Remember initramfs is temporary. Its purpose is to help Linux access the actual root filesystem.

---

## 9. ⚡ Kernel Takes Control

After the bootloader transfers execution, the Linux kernel takes control of the computer.

It initializes:

- CPU and memory management.
- Process scheduling.
- Interrupt handling.
- Device drivers.
- Storage and networking.
- Filesystem support.

Once the real root filesystem is mounted, the kernel starts the first userspace process.

On most modern Linux distributions, this process is systemd.

### What is systemd?

> [!abstract] Definition systemd is an initialization system and service manager responsible for starting and managing Linux services.

It is normally the first userspace process.

Its process ID is:

```
PID = 1
```

Systemd starts system services, prepares the login environment and manages background processes.

Eventually, the system becomes ready for user interaction.

---

## 10. 🎯 Complete UEFI Linux Boot Sequence

```
1. POWER ON
      │
      ▼
2. CPU RESET
      │
      ▼
3. UEFI FIRMWARE
      │
      ▼
4. HARDWARE INITIALIZATION
      │
      ▼
5. READ NVRAM BOOT ENTRIES
      │
      ▼
6. LOCATE EFI SYSTEM PARTITION
      │
      ▼
7. LOAD BOOTLOADER (GRUB)
      │
      ▼
8. LOAD LINUX KERNEL
      │
      ▼
9. LOAD initramfs INTO RAM
      │
      ▼
10. KERNEL INITIALIZATION
      │
      ▼
11. PREPARE ROOT FILESYSTEM
      │
      ▼
12. MOUNT REAL ROOT
      │
      ▼
13. START systemd (PID 1)
      │
      ▼
14. START SYSTEM SERVICES
      │
      ▼
15. LOGIN / DESKTOP
```

---

## 🧠 Final Summary — What Should You Remember?

|Component|Simple explanation|
|---|---|
|BIOS / UEFI|Firmware that initializes hardware and starts the boot process|
|ESP|FAT32 partition containing EFI boot applications|
|Bootloader|Program that loads the Linux kernel|
|Kernel|Core of Linux that manages hardware and system resources|
|initramfs|Temporary filesystem used during early boot|
|Root filesystem|Contains the installed Linux operating system|
|systemd|Starts and manages system services|

> [!success] The Most Important Concept
> 
> **UEFI → ESP → Bootloader → Kernel + initramfs → Root Filesystem → systemd → Userspace**
> 
> Think of it this way:
> 
> - **UEFI:** Finds and starts the bootloader.
> - **ESP:** Stores the bootloader files.
> - **Bootloader:** Loads the kernel.
> - **Kernel:** Starts and manages Linux.
> - **initramfs:** Helps the kernel access the real root filesystem.
> - **systemd:** Starts the system services.
> 
> That's how a powered-off computer becomes a running Linux system.

