# 🐧 The Kernel — The Core of an Operating System

> [!abstract] The big picture The **kernel** is the core of an operating system. It manages hardware, memory, processes and communication between software and physical devices.

![[function-of-kernel-diagram.png|441]]

## 🧠 1. Where does the kernel fit?


```
👤 USER
   ↓
📦 APPLICATIONS
   ↓
💻 SYSTEM LIBRARIES / APIs
   ↓
🐧 KERNEL
   ↓
⚙️ DEVICE DRIVERS
   ↓
🖥️ HARDWARE
```

> [!important] The kernel acts as the central manager between applications and hardware.
It provides a controlled interface between software and physical components.

## 🎯 2. What does the kernel do?

Its main responsibilities:

- 🧠 **Process management** — manages running programs.
- 💾 **Memory management** — allocates and releases RAM.
- 🔌 **Device management** — coordinates hardware through drivers.
- 🌐 **Networking** — manages network communication.
- 📁 **File systems** — manages access to stored data.
- 🔐 **Security** — controls permissions and access.
- ⏱️ **Scheduling** — decides which processes get CPU time.

## ⚙️ 3. Kernel in action

Example: An application requests data from the network.

```
🌐 Browser requests a webpage
          ↓
💻 System networking API
          ↓
🐧 Kernel networking subsystem
          ↓
⚙️ Network driver
          ↓
🧩 Network chipset
          ↓
📡 Network hardware
```

The kernel coordinates the operation without requiring the browser to control the hardware directly.

## 🧩 4. Important kernel concepts

|Concept|Meaning|
|---|---|
|Process|A running program|
|Thread|A unit of execution|
|Scheduler|Decides which process runs|
|System call|Interface between software and kernel|
|Module|Dynamically loadable kernel component|
|Driver|Controls a hardware device|
|Virtual memory|Gives processes isolated memory spaces|
|Kernel space|Privileged execution area|
|User space|Area where ordinary applications run|

## 💻 5. Useful Linux commands


```bash
# Kernel version
uname -r

# Kernel information
uname -a

# Kernel messages
dmesg

# Currently loaded modules
lsmod

# Load a kernel module
sudo modprobe module_name

# Kernel and system information
cat /proc/version

# Kernel parameters
sysctl -a
```

## 🔍 6. Example: System calls

Applications request kernel services through system calls.

Python example:

```python
import os

# Request the process ID
print(os.getpid())

# Request the current working directory
print(os.getcwd())
```

These operations use operating-system services exposed through system calls.

## 🏗️ 7. Kernel architectures

Operating systems can use different kernel architectures.

### 🧱 Monolithic kernel

Most core operating-system services operate inside kernel space.

- High integration between kernel components.
- Drivers and core services can operate with kernel privileges.
- Can be modular.

Examples:

- Linux
- FreeBSD

### 🧩 Microkernel

Keeps the kernel minimal and moves more operating-system services into user space.

- Smaller privileged kernel.
- Services communicate through message passing.
- Greater separation between components.

Example:

- MINIX 3

### 🔀 Hybrid kernel

Combines concepts from monolithic and microkernel architectures.

- Uses a microkernel-inspired design.
- Keeps many services inside kernel space.
- Balances performance and modularity.

Examples:

- Windows NT
- Apple's XNU

> [!important] Important distinction Hybrid kernels are not simply microkernels with another name. Their actual implementation can differ considerably.

## 🖥️ 8. What kernels do other operating systems use?

Not every operating system uses Linux. Windows, macOS and other systems have their own kernel implementations.

### 🪟 Windows — Windows NT Kernel

Windows uses the **Windows NT kernel architecture**, developed by Microsoft.

Its kernel is part of the Windows NT operating-system family.

Main components:

- **NT Kernel** — low-level scheduling, synchronization and processor management.
- **Executive** — memory, processes, security and I/O management.
- **HAL** — Hardware Abstraction Layer.
- **Drivers** — communicate with physical hardware.


```
🪟 Windows Applications
          ↓
     Windows APIs
          ↓
    Windows Executive
          ↓
      NT Kernel
          ↓
         HAL
          ↓
    Device Drivers
          ↓
       HARDWARE
```

Examples of Windows kernel-related files:

```
ntoskrnl.exe  → Windows NT kernel
hal.dll       → Hardware Abstraction Layer
win32k.sys    → Windows graphics subsystem
```

### 🍎 macOS — XNU Kernel

macOS uses **XNU**, Apple's kernel.

XNU combines three important technologies:

- **Mach** — task management, scheduling, virtual memory and inter-process communication.
- **BSD** — Unix functionality, networking, processes and permissions.
- **I/O Kit** — hardware device and driver framework.

```
🍎 macOS Applications
          ↓
      System APIs
          ↓
     BSD Subsystem
          ↓
       Mach Layer
          ↓
       I/O Kit
          ↓
     Device Drivers
          ↓
        HARDWARE
```

XNU combines Mach and BSD functionality rather than operating as a pure microkernel.

### 🤖 Android — Linux Kernel

Android uses the Linux kernel, with additional Android-specific components and modifications.

Its software architecture includes:

- Linux kernel — hardware, memory, processes and security.
- HAL — Hardware Abstraction Layer.
- Android Runtime (ART) — executes Android applications.
- Android Framework — application services and APIs.


```
📱 Android Applications
          ↓
   Android Framework
          ↓
  Android Runtime (ART)
          ↓
     Native Libraries
          ↓
    Android HAL
          ↓
    Linux Kernel
          ↓
       HARDWARE
```

### 🌐 ChromeOS — Linux Kernel

ChromeOS also uses the Linux kernel.

It combines Linux kernel functionality with Google's operating-system environment and Chrome browser ecosystem.

```
🌐 Chrome / Applications
          ↓
    ChromeOS Services
          ↓
      Linux Kernel
          ↓
     Device Drivers
          ↓
        HARDWARE
```

### 🖥️ FreeBSD — FreeBSD Kernel

FreeBSD is a Unix-like operating system with its own kernel.

It provides:

- Process and memory management.
- Networking stack.
- File systems.
- Device drivers.
- Security and permissions.

It is commonly used in servers, networking infrastructure and other systems.

## 📊 9. Operating systems compared

|Operating System|Kernel|Architecture|
|---|---|---|
|🐧 Linux|Linux|Monolithic|
|🪟 Windows|Windows NT|Hybrid|
|🍎 macOS|XNU|Hybrid|
|📱 iOS|XNU|Hybrid|
|🤖 Android|Linux|Modified monolithic|
|🌐 ChromeOS|Linux|Monolithic|
|🖥️ FreeBSD|FreeBSD|Monolithic|

> [!tip] Remember Android, ChromeOS and Linux distributions share the Linux kernel, but they are different operating systems with different user spaces, services and application environments.

## 🔄 10. What makes operating systems different?

Even though operating systems perform similar tasks, they can implement them differently.

Three important layers distinguish them:

**1. Kernel**

- Manages hardware and system resources.
- Implements scheduling, memory and networking.

**2. System APIs and libraries**

- Provide interfaces for applications.
- Examples: Windows API, POSIX APIs and Apple's system frameworks.

**3. User space**

- Contains applications, background services and system utilities.
- Defines much of the user-facing operating-system experience.

```
             OPERATING SYSTEM
                    |
          +---------+---------+
          |                   |
       USER SPACE          KERNEL SPACE
          |                   |
    Applications          Memory Manager
    System Services       Process Scheduler
    Libraries             Networking
    System Tools          Device Drivers
          |                   |
          +---------+---------+
                    |
                 HARDWARE
```

## 🧠 11. The key concept


```
APPLICATION = What the user wants to do
API         = Interface used by applications
SYSTEM CALL = Request for a kernel service
KERNEL      = Manages system resources
DRIVER      = Controls specific hardware
HARDWARE    = Performs the physical operation
```

> [!important] Remember The kernel is the operating system's central manager. Linux, Windows and macOS use different kernel implementations, but all perform the fundamental job of managing hardware and providing services to software.

## 📚 12. References & Further Learning

YouTube resources for understanding the Linux kernel and operating-system concepts:

1. 🎥 ![Video 1 — Kernel concepts](https://www.youtube.com/watch?v=JDfo2Lc7iLU)
2. 🎥 ![Video 2 — Kernel learning](https://www.youtube.com/watch?v=IvGdY6luTtU)
3. 🎥 ![Video 3 — Further explanation](https://www.youtube.com/watch?v=5S-tTDeFZfY)

---
