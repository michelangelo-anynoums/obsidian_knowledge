# 💻 Operating Systems (OS)

> [!abstract] An **Operating System (OS)** is the software that manages computer hardware and software, allowing applications to run.

Examples: Linux, Windows, macOS, Android.

> [!abstract] **How Does Linux Boot Process Work?** ![Explained!](https://youtu.be/XpFsMB6FoOs)

> [!important] **Linux boot process Explained** ![Explained!](https://youtu.be/lLg0dp9Pic8)
## 1. ⚙️ Kernel

The **kernel** is the core of the operating system. It manages hardware and system resources.

Main responsibilities:

- CPU management
- Memory management
- Process management
- Device management
- File systems

```bash
# Linux: Display kernel information
uname -r

# Show system information
uname -a
```

## 2. 🔄 Processes & Threads

A **process** is a running program.

A **thread** is a unit of execution within a process.

- Process → Independent execution environment.
- Thread → Shares resources with other threads in the same process.

```python
import threading

def task():
    print("Thread running!")

t = threading.Thread(target=task)
t.start()
t.join()
```

## 3. 🧠 Memory Management

The OS allocates and manages RAM for running programs.

Important concepts:

- **RAM:** Temporary working memory.
- **Virtual Memory:** Gives processes their own virtual address space.
- **Paging:** Divides memory into fixed-size blocks.
- **Swap:** Uses storage when RAM is under pressure.

```bash
# Linux: Check memory usage
free -h

# Display memory information
cat /proc/meminfo
```

## 4. ⏱️ CPU Scheduling

The OS decides which process gets CPU time.

Common algorithms:

|Algorithm|Description|
|---|---|
|FCFS|First process to arrive runs first|
|SJF|Shortest job first|
|Round Robin|Each process gets a time slice|
|Priority|Higher-priority processes run first|

```
P1 → P2 → P3 → P1 → P2 → P3
```

Example of Round Robin scheduling.

## 5. 📁 File Systems

A file system organizes and stores data on a storage device.

Examples:

- NTFS → Windows
- ext4 → Linux
- APFS → macOS
- FAT32 → Removable storage


```bash
# List files
ls -la

# Check disk usage
df -h

# Show directory size
du -sh .
```

## 6. 🔐 System Calls

System calls allow programs to request services from the kernel.

Examples:

- `open()` → Open a file.
- `read()` → Read data.
- `write()` → Write data.
- `fork()` → Create a process (Unix/Linux).
- `exec()` → Execute a program.

```c
#include <unistd.h>

int main() {
    write(1, "Hello OS!\n", 10);
    return 0;
}
```

## 7. 🔒 Concurrency & Synchronization

Multiple processes or threads may access shared resources.

Important concepts:

- **Race Condition:** Result depends on execution timing.
- **Mutex:** Allows one thread at a time into a protected section.
- **Semaphore:** Controls access using a counter.
- **Deadlock:** Processes wait indefinitely for resources held by each other.

```python
import threading

lock = threading.Lock()

def task():
    with lock:
        print("Safe access to shared resource")
```

## 8. 🌐 User Mode vs Kernel Mode

Two execution modes that help protect the system.

- **User Mode:** Applications run with restricted privileges.
- **Kernel Mode:** The kernel can access privileged hardware and system operations.

```
      APPLICATIONS
            |
         USER MODE
            |
       SYSTEM CALLS
            |
        KERNEL MODE
            |
         HARDWARE
```

---

## 📚 Best Book

**1. Modern Operating Systems — Andrew S. Tanenbaum & Herbert Bos**

Excellent for understanding OS architecture, design and implementation.

---

💡 **Key idea:** An operating system is the bridge between applications and hardware. It manages resources, coordinates execution and protects the system.

