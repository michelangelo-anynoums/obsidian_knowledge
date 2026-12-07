# ⚡ From Power Button to Linux — The Boot Process

> [!abstract] 💡 Concept When we press the power button, the computer executes a sequence of hardware and software initialization stages until the operating system is ready to run applications.

## 🔄 1. Power On — Hardware Initialization

```
Power Button
     │
     ▼
Power Supply (PSU)
     │
     ▼
Motherboard Receives Power
     │
     ▼
CPU Reset
     │
     ▼
BIOS / UEFI Starts
```

- **PSU:** Supplies electrical power to computer components.
- **CPU Reset:** CPU starts executing from its predefined reset state.
- **BIOS/UEFI:** Firmware responsible for initializing hardware and starting the boot process.

## 🧠 2. POST — Power-On Self-Test

Firmware performs basic hardware checks and initialization.

```
CPU Initialization
       │
       ▼
Memory (RAM) Detection
       │
       ▼
Hardware Initialization
       │
       ▼
POST Complete
```

The firmware initializes essential devices, including memory, graphics and storage controllers.

If a critical component fails, the system may report an error or stop booting.

## 💾 3. Boot Device Selection

UEFI identifies an available boot device according to its boot configuration.

```
UEFI
 │
 ▼
Boot Order
 │
 ▼
SSD / HDD / USB
 │
 ▼
EFI System Partition
 │
 ▼
EFI Bootloader
```

On a typical Linux installation, UEFI loads an EFI executable such as:

```
/EFI/ubuntu/grubx64.efi
```

The EFI System Partition (ESP) contains bootloader files.

## 🚀 4. Bootloader — GRUB

The bootloader loads the Linux kernel and its initial RAM filesystem.

```
UEFI
 │
 ▼
GRUB
 │
 ├── Linux Kernel (vmlinuz)
 │
 └── initramfs
       │
       ▼
    Kernel Starts
```

Example GRUB configuration entry:

```bash
menuentry 'Linux' {
    linux /boot/vmlinuz root=UUID=xxxx ro
    initrd /boot/initrd.img
}
```

- **GRUB:** Bootloader that selects and loads an operating system.
- **vmlinuz:** Compressed Linux kernel image.
- **initramfs:** Temporary root filesystem containing tools and modules needed during early boot.

## 🐧 5. Linux Kernel Initialization

The kernel takes control of the computer.

It initializes essential operating system components:

- CPU and memory management.
- Interrupt handling.
- Scheduler and process management.
- Device drivers.
- Kernel subsystems.
- Filesystems.

```
GRUB
 │
 ▼
Linux Kernel
 │
 ▼
Memory Management
 │
 ▼
Scheduler Initialization
 │
 ▼
Device Driver Initialization
 │
 ▼
Mount Root Filesystem
 │
 ▼
Start PID 1
```

The kernel uses initramfs when necessary to locate and mount the real root filesystem.

## ⚙️ 6. PID 1 — Init System

Once the root filesystem is ready, the kernel starts the first userspace process:

```bash
/sbin/init
```

On most modern Linux distributions, this is:

```bash
systemd
```

Its process ID is always:

```bash
PID = 1
```

Systemd starts and manages system services, devices, mounts and other startup targets.

Example:

```bash
systemctl status
```

Typical startup services:

```
systemd
   │
   ├── udev          → Device management
   ├── NetworkManager → Network connectivity
   ├── sshd          → SSH service
   ├── cron          → Scheduled tasks
   └── display-manager → Graphical login
```

## 🔌 7. Device Detection and Driver Loading

Linux discovers and manages hardware devices.

For example, when a USB device is connected:

```
USB Connection
      │
      ▼
USB Core
      │
      ▼
Enumeration
      │
      ▼
Driver Matching
      │
      ▼
Driver Binding
      │
      ▼
Device Available
```

Linux also uses `udev` to manage device events and populate `/dev` with device nodes when appropriate.

Useful commands:

```bash
lsusb
lspci
lsblk
ls /dev
dmesg
```

## 🌐 8. Userspace and Graphical Environment

System services initialize the remaining operating environment.

```
systemd
   │
   ▼
System Services
   │
   ├── Networking
   ├── Audio
   ├── Logging
   ├── Device Management
   │
   ▼
Display Manager
   │
   ▼
Login Screen
   │
   ▼
Desktop Environment
   │
   ▼
User Applications
```

Examples of desktop environments:

- GNOME
- KDE Plasma
- XFCE

At this point, the user can log in, open applications, access files and communicate with hardware.

## 🧩 9. From Application to Hardware

Once Linux is running, applications interact with hardware through kernel interfaces.

Example: Reading a file from a USB storage device.

```
Application
     │
     ▼
  read()
     │
     ▼
System Call
     │
     ▼
Linux Kernel
     │
     ▼
VFS / Block Layer
     │
     ▼
USB Storage Driver
     │
     ▼
USB Core
     │
     ▼
Host Controller
     │
     ▼
USB Device
```

The kernel manages access to hardware and transfers data between devices and applications.

---

## 🎯 Complete Boot Sequence

```
1. Power Button
       ↓
2. PSU Supplies Power
       ↓
3. CPU Reset
       ↓
4. BIOS / UEFI
       ↓
5. POST
       ↓
6. Boot Device Selection
       ↓
7. GRUB Bootloader
       ↓
8. Linux Kernel + initramfs
       ↓
9. Kernel Initialization
       ↓
10. Root Filesystem Mount
       ↓
11. systemd (PID 1)
       ↓
12. Device & Service Initialization
       ↓
13. Login Manager
       ↓
14. Desktop Environment
       ↓
15. Applications Ready
```

> [!success] 🧠 Key Takeaway **Firmware initializes hardware → Bootloader loads the kernel → Kernel manages hardware and resources → systemd starts userspace services → Desktop and applications become available.**
> 
> Linux is now fully operational, managing processes, memory, filesystems, devices and communication between software and hardware.
