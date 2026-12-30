# 💽 Linux Data Recovery — Communication Flow

> [!abstract] Understanding how data travels from an application to a failing disk.

![[linux-kernel-architecture-diagram.png]]

## 🔄 The communication chain

```
Application
    ↓
System Calls (open, read, ioctl)
    ↓
VFS / Block Layer (kernel)
    ↓
Device Driver
    ↓
Storage Controller
    ↓
Physical HDD / SSD
```

### 1. 🖥️ Application

The recovery tool requests data from the disk.

```bash
ddrescue /dev/sda image.img map.log
```

### 2. 🔗 System Calls

The application communicates with the **kernel** through **system calls.**

Examples:

- `open()` — access a device.
- `read()` — request data.
- `ioctl()` — send device-specific commands.

### 3. ⚙️ Kernel

> [!abstract] The kernel handles requests, manages I/O operations and coordinates hardware communication.

> [!warning] **Interrupts:** Hardware signals used to notify the CPU about events, such as completed I/O operations or errors.

![[linux-kernel-structure-diagram.png|504]]
### 4. 🔌 Device Driver

> [!important] The driver translates kernel requests into hardware-specific operations.
It handles communication with the storage controller and device.

### 5. 💾 Failing Hard Drive

The physical device receives commands and returns data — or reports errors.

---

## 🎯 Recovery Strategy

The goal is to understand and control each communication layer:

```
ENUMERATION
    ↓
DEVICE IDENTIFICATION
    ↓
ACCESS CONTROL
    ↓
READ OPERATIONS
    ↓
ERROR HANDLING
    ↓
DATA IMAGING
    ↓
RECOVERY
```

**Useful Linux commands:**

```bash
# Enumerate block devices
lsblk

# Identify device information
udevadm info --query=all --name=/dev/sda

# Monitor kernel messages
dmesg -w

# Inspect device errors and health
smartctl -a /dev/sda

# Create a recovery image
ddrescue -f -n /dev/sda image.img map.log
```

## 🧠 Key Concept

**Each layer provides a different level of control.**

Understanding the communication chain helps identify where failures occur and choose the safest way to access and recover data.

![[kernel-in-operation-system-high-level.png]]

---
