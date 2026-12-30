# 🐧 Linux Boot Process

> [!abstract] Overview The Linux boot process describes how a computer goes from being powered off to running a fully functional operating system.

## 🔄 Boot Sequence

```
POWER ON
   ↓
BIOS / UEFI
   ↓
BOOTLOADER (GRUB)
   ↓
KERNEL
   ↓
INITRAMFS
   ↓
INIT SYSTEM (systemd)
   ↓
SERVICES & TARGETS
   ↓
LOGIN SCREEN / SHELL
```

## 1️⃣ BIOS / UEFI — Hardware Initialization

The firmware initializes the hardware and looks for a bootable device.

- **BIOS:** Traditional firmware.
- **UEFI:** Modern firmware that supports GPT and EFI boot entries.

> [!important] UEFI typically loads the bootloader from the EFI System Partition (ESP).

```bash
# Check UEFI boot mode
ls /sys/firmware/efi
```

If the directory exists, the system booted using UEFI.

## 2️⃣ Bootloader — GRUB

The bootloader loads the Linux kernel into memory.

> [!important] **GRUB** (GRand Unified Bootloader) is commonly used.

![[efi-system-partition-image.png|380]]

Main responsibilities:

- Display the boot menu.
- Select an operating system or kernel.
- Pass boot parameters to the kernel.

```bash
# View installed kernel versions
ls /boot/vmlinuz*

# View GRUB configuration
cat /etc/default/grub
```

Example kernel parameters:

```
quiet splash
```

- `quiet` → Reduces boot messages.
- `splash` → Displays a graphical boot screen.

## 3️⃣ Kernel — Linux Core

> [!important] The kernel is loaded into RAM and takes control of the system.

It initializes and manages:

- CPU and memory.
- Hardware drivers.
- Filesystems.
- Processes and system resources.

```bash
# Check running kernel version
uname -r

# View kernel boot messages
dmesg
```

> [!warning] 💡 The kernel is responsible for managing communication between hardware and software.

## 4️⃣ Initramfs — Temporary Root Filesystem

Before mounting the real root filesystem, Linux may need additional drivers and tools.

> [!important] **Initramfs** provides a temporary environment containing the tools required to:

- Load necessary drivers.
- Detect storage devices.
- Unlock encrypted partitions.
- Find and mount the real root filesystem.

```bash
# Check initramfs files
ls /boot/initrd.img*
```

Once the real root filesystem is available, the system switches to it.

## 5️⃣ Init System — systemd

The kernel starts the first userspace process: **PID 1**.

On most modern Linux distributions, this is `systemd`.

```bash
# Check PID 1
ps -p 1 -o pid,comm

# Check systemd version
systemctl --version
```

> [!danger] `systemd` is responsible for starting and managing services, mounts, sockets and other system components.

## 6️⃣ Services & Targets

Systemd starts the services required by the system.

Examples:

```bash
# Check running services
systemctl --type=service --state=running

# Check current boot target
systemctl get-default

# Check boot performance
systemd-analyze

# Show services sorted by startup time
systemd-analyze blame
```

### Common systemd Targets

|Target|Description|
|---|---|
|`poweroff.target`|Shut down system|
|`rescue.target`|Single-user recovery mode|
|`multi-user.target`|Multi-user, text-based mode|
|`graphical.target`|Graphical desktop environment|
|`reboot.target`|Reboot system|

```bash
# Set graphical mode as default
sudo systemctl set-default graphical.target

# Set text-based mode as default
sudo systemctl set-default multi-user.target
```

## 7️⃣ Login — System Ready

Once the required services are running, the system presents a login prompt or graphical display manager.

You can now interact with Linux through:

- 🖥️ GUI (Graphical User Interface).
- 💻 TTY (Terminal).
- 🐚 Shell (Bash, Zsh, etc.).

---

## 🔍 Useful Boot Troubleshooting Commands

```bash
# Current boot logs
journalctl -b

# Previous boot logs
journalctl -b -1

# Kernel messages
dmesg

# Boot duration
systemd-analyze

# Failed services
systemctl --failed

# Service status
systemctl status ssh
```

## 🧠 Key Takeaway

```
BIOS / UEFI → Finds and starts the bootloader

GRUB → Loads the kernel

KERNEL → Initializes hardware and manages resources

INITRAMFS → Prepares access to the real root filesystem

SYSTEMD → Starts system services

TARGETS → Defines the system's operating state

LOGIN → System ready for the user
```

> [!tip] Remember The kernel starts the operating system, while `systemd` brings the userspace environment to life.

---

## 📚 References

🎥 **Video tutorials**

- ![Linux Boot Process Explained](https://www.youtube.com/watch?v=XpFsMB6FoOs)
- ![Linux Boot Process](https://www.youtube.com/watch?v=lLg0dp9Pic8)

📖 **Additional reading**

- [Linux Kernel Documentation](https://docs.kernel.org/)
- [systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/)

