# 🖥️ Hypervisor & Virtualization

## 1. What is a Hypervisor?

A **hypervisor (VMM — Virtual Machine Monitor)** is a software layer that allows multiple operating systems to run simultaneously on the same physical machine.

It creates virtual hardware for each VM and manages access to the real hardware.

![[Pasted image 20261208170643.png|451]]

**Example:**

One physical computer can run:

- 🐧 Ubuntu VM
- 🪟 Windows VM
- 🐉 Kali Linux VM

Each VM behaves like an independent computer.

---

## 2. Types of Hypervisors

### Type 1 — Bare Metal

Runs directly on physical hardware.

```
       VM 1       VM 2       VM 3
         |          |          |
    +----------------------------+
    |         Hypervisor         |
    +----------------------------+
    |        Physical Hardware   |
    +----------------------------+
```

**Examples:**

- VMware ESXi
- Microsoft Hyper-V
- Xen
- KVM

Commonly used in servers and data centers.

### Type 2 — Hosted

Runs as an application inside an existing operating system.

```
       VM 1          VM 2
         |             |
    +---------------------+
    |     Hypervisor      |
    +---------------------+
    |      Host OS        |
    +---------------------+
    |  Physical Hardware  |
    +---------------------+
```

**Examples:**

- Oracle VirtualBox
- VMware Workstation
- VMware Fusion
- Parallels Desktop

Commonly used on personal computers for testing and development.

---

## 3. ⚙️ How Does It Actually Work?

The hypervisor sits between virtual machines and physical hardware.

It manages four important resources:

|Resource|Hypervisor responsibility|
|---|---|
|CPU|Shares processor time|
|RAM|Maps virtual memory to physical memory|
|Storage|Provides virtual disks|
|Network|Provides virtual network interfaces|

Let's look underneath.

### 🧠 A. CPU Virtualization

A physical CPU can execute instructions from different VMs.

The hypervisor schedules CPU time between them.

Modern processors provide hardware virtualization:

- Intel → VT-x
- AMD → AMD-V

These extensions introduce special execution modes.

```
Hypervisor → VMX Root Mode
Guest OS   → VMX Non-Root Mode
```

The guest OS can run normally, including its own kernel.

When a guest performs an operation that requires hypervisor intervention, the CPU can trigger a **VM Exit**.

```
Guest executes instruction
          |
          v
   CPU detects event
          |
          v
       VM Exit
          |
          v
 Hypervisor handles event
          |
          v
       VM Entry
          |
          v
    Guest continues
```

**Important:** Most ordinary guest instructions execute directly on the CPU. The hypervisor doesn't emulate every instruction.

### 🧠 B. Memory Virtualization

Each VM believes it has its own physical RAM.

However, its memory is backed by the host's actual memory.

The CPU uses two levels of address translation:

```
Guest Virtual Address
          |
          v
Guest Physical Address
          |
          v
Host Physical Address
```

The hypervisor and CPU hardware manage these mappings.

Technologies:

- Intel → EPT (Extended Page Tables)
- AMD → NPT (Nested Page Tables)

This allows multiple VMs to use isolated memory spaces.

### 💾 C. Storage Virtualization

A VM sees a virtual hard drive.

For example:

```
Windows VM
    |
    v
Virtual Disk: 50 GB
    |
    v
Host Storage: SSD
```

The virtual disk is commonly stored as a file on the host.

Examples:

- `.vdi` → VirtualBox
- `.vmdk` → VMware
- `.qcow2` → QEMU

The hypervisor or its virtualization stack handles disk requests.

### 🌐 D. Network Virtualization

A VM receives a virtual network card (vNIC).

```
       VM 1             VM 2
        |                |
      vNIC             vNIC
        |                |
    +----------------------+
    |    Virtual Switch    |
    +----------------------+
              |
         Physical NIC
              |
           Network
```

A virtual switch connects VMs to each other or to an external network.

---

## 4. 🔬 KVM, QEMU & Libvirt

A popular Linux virtualization stack consists of three components.

|Component|Purpose|
|---|---|
|KVM|CPU and memory virtualization|
|QEMU|Virtual hardware and device emulation|
|Libvirt|VM management|

**How they work together:**

```
        virt-manager / virsh
                 |
                 v
              Libvirt
                 |
                 v
               QEMU
                 |
                 v
                KVM
                 |
                 v
           Physical CPU
```

- **KVM:** Linux kernel virtualization infrastructure.
- **QEMU:** Creates virtual devices such as disks, network cards and other hardware.
- **Libvirt:** Provides tools and APIs to create, configure and manage VMs.

KVM uses Intel VT-x or AMD-V when available.

---

## 5. 🛠️ Popular Virtualization Software

|Software|Type / Technology|Platform|
|---|---|---|
|VMware ESXi|Type 1|Dedicated servers|
|Hyper-V|Type 1|Windows|
|KVM|Type 1|Linux|
|Xen|Type 1|Linux / servers|
|VirtualBox|Type 2|Windows / Linux / macOS|
|VMware Workstation|Type 2|Windows / Linux|
|VMware Fusion|Type 2|macOS|
|Parallels Desktop|Hosted virtualization|macOS|
|Proxmox VE|KVM + LXC|Linux|

💡 **Note:** Proxmox VE is a virtualization management platform built around KVM and LXC, rather than a hypervisor itself.

---

## 6. 🧩 Hypervisor vs Container

They are not the same thing.

**Virtual Machines:**

- Each VM runs its own operating system kernel.
- Virtual hardware is provided.
- Stronger isolation boundary than ordinary containers.

**Containers:**

- Share the host operating system kernel.
- Isolated processes and resources.
- Generally lighter and faster to start.

```
VIRTUAL MACHINES

+----------+  +----------+
| Apps     |  | Apps     |
| Guest OS |  | Guest OS |
+----------+  +----------+
|       Hypervisor      |
+-----------------------+
|     Hardware          |
+-----------------------+


CONTAINERS

+----------+  +----------+
| Apps     |  | Apps     |
|Container |  |Container |
+----------+--+----------+
|       Host OS          |
+-----------------------+
|       Hardware         |
+-----------------------+
```

---

## 7. 🎯 Key Takeaways

- Hypervisor = Manages virtual machines and hardware resources.
- Type 1 = Runs directly on hardware.
- Type 2 = Runs on a host operating system.
- VT-x / AMD-V = Hardware CPU virtualization support.
- EPT / NPT = Hardware-assisted memory translation.
- KVM = Linux virtualization infrastructure.
- QEMU = Virtual hardware emulation.
- Containers = Share the host kernel.

**Mental model:** A hypervisor makes one physical computer behave like several independent computers.

---

## 📚 Learning Resources

🎥 **Video 1:** [Hypervisor & Virtualization](https://www.youtube.com/watch?v=UBVVq-xz5i0)

🎥 **Video 2:** [Virtualization Explained](https://www.youtube.com/watch?v=FZR0rG3HKIk)

📖 **Additional reading:**

- [Red Hat — What is a Hypervisor?](https://www.redhat.com/en/topics/virtualization/what-is-a-hypervisor)
- [IBM — What Are Hypervisors?](https://www.ibm.com/think/topics/hypervisors)


---

