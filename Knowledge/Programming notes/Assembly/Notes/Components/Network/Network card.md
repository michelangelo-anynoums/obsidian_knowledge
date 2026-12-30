# 🌐 Computer Networks & NIC

> [!abstract] 💡 What is a network? A **network** connects computers and devices so they can communicate and share resources, files and Internet access.

![[wireless-wifi-adapter-image-example.png|382]]

## 🖥️ 1. NIC – Network Interface Card

A **NIC (Network Interface Card)** allows a computer to connect to a network.

- 🔌 Wired NIC → Uses an Ethernet cable.
- 📡 Wireless NIC → Uses Wi-Fi.
- 🏷️ MAC Address → Unique hardware address assigned to a network interface.

```
PC
 ├── Wired NIC    → Ethernet cable
 └── Wireless NIC → Wi-Fi
```

### 🔍 Example: MAC Address

```
00:1A:2B:3C:4D:5E
```

_Identifies a network interface on a local network._

## 🔌 2. Wired Network Card

![[ethernet-adapter-example.png|334]]

> [!abstract] A wired network card connects a PC using an Ethernet cable.

**Common features:**

- RJ45 port
- Ethernet connection
- Network speeds: 100 Mbps, 1 Gbps, 2.5 Gbps, 10 Gbps

```
PC → NIC → Ethernet Cable → Router
```

## 📡 3. Network Devices

|Device|Function|
|---|---|
|🌐 Modem|Connects to the ISP's network|
|📡 Router|Connects networks and routes traffic|
|🔀 Switch|Connects devices within a LAN|
|📶 Access Point|Provides Wi-Fi access|
|🔁 Repeater|Extends a network signal|
|🛡️ Firewall|Filters network traffic|

### 🧩 Typical Home Network

```
       🌍 INTERNET
            │
         MODEM
            │
         ROUTER
            │
         SWITCH
        ┌───┴────┐
       PC       Printer
       
       📶 Wi-Fi
          │
        Laptop
```

## 🌍 4. Types of Networks

| Network | Meaning                   | Example       |
| ------- | ------------------------- | ------------- |
| PAN     | Personal Area Network     | Bluetooth     |
| LAN     | Local Area Network        | Home / Office |
| WLAN    | Wireless LAN              | Wi-Fi         |
| MAN     | Metropolitan Area Network | City network  |
| WAN     | Wide Area Network         | Internet      |

## 🔗 5. Network Connectors & Cables

|Connector / Cable|Purpose|
|---|---|
|🔌 RJ45|Ethernet networks|
|📞 RJ11|Telephone lines|
|🧵 Fiber Optic|High-speed data transmission|
|🔗 Coaxial|Cable Internet / TV|
|🪢 Ethernet (UTP)|Wired network connection|

### Ethernet Cable Categories

```
Cat5e → Up to 1 Gbps
Cat6  → Up to 10 Gbps (limited distance)
Cat6a → Up to 10 Gbps
Cat8  → Up to 40 Gbps (short distances)
```

_Actual speed depends on cable length, equipment and installation._

## 💻 6. Basic Network Commands

### Windows CMD

```
ipconfig
```

Displays IP configuration.

```
ipconfig /all
```

Displays detailed network adapter information.

```
ping google.com
```

Tests network connectivity.

```
getmac
```

Displays MAC addresses.

```
tracert google.com
```

Shows the route taken by network packets.

## 🧠 Remember

- 🖥️ NIC = Connects a computer to a network.
- 🔌 Ethernet = Wired connection.
- 📡 Wi-Fi = Wireless connection.
- 🌐 Modem = Connects to the ISP.
- 🚦 Router = Routes network traffic.
- 🔀 Switch = Connects devices in a LAN.
- 🏷️ MAC = Hardware interface address.
- 🌍 IP = Logical network address.

---

## 🎥 References

**NIC & Network Card**

- [▶️ Network Interface Card (NIC)](https://www.youtube.com/watch?v=m9evUZtkEAc)

**Network Devices**

- [▶️ Network, Modem, Router and More](https://www.youtube.com/watch?v=5_GDs-SCYuo)

**Network Connectors**

- [▶️ Network Connectors](https://www.youtube.com/watch?v=ktTtAQIvYkg)

**Network Cables**

- ![▶️ Network Cables](https://www.youtube.com/watch?v=vghPPvFXrkY)


---

# 📡 From Electromagnetic Waves to Software

> [!abstract] The big picture How does a wireless signal become something your computer can understand and use?

## 🔄 1. The complete flow

```
📡 Electromagnetic Waves
          ↓
📶 Antenna
          ↓
📻 Radio / Modem
          ↓
🧩 Chipset
          ↓
⚙️ Driver
          ↓
🐧 Kernel
          ↓
💻 Operating System
          ↓
📦 Application Software
```

## 🧩 2. What is a chipset?

> [!important] A **chipset** is a collection of electronic circuits (or an integrated chip) responsible for managing communication between hardware components.
In a network adapter, the chipset is the hardware intelligence that processes and coordinates network communication.

> [!abstract] Think of it as the **hardware communication manager**.

### 🎯 Its main roles

- Receives processed signals from the radio/modem.
- Processes network data.
- Manages data transmission and reception.
- Handles hardware operations and communication.
- Exchanges data with the computer through its hardware interface.
- Works with the driver to expose its capabilities to the OS.

### 💡 Example

```
Wi-Fi signal received
        ↓
Radio converts signal into digital data
        ↓
Chipset processes network frames
        ↓
Driver communicates with chipset
        ↓
Kernel receives network data
        ↓
Application uses the data
```

## 🏷️ 3. Popular chipset manufacturers

|Manufacturer|Common products|
|---|---|
|Realtek|Wi-Fi, Ethernet, audio|
|Intel|Wi-Fi, Ethernet|
|Qualcomm|Wi-Fi, mobile networking|
|Broadcom|Wi-Fi, Bluetooth, networking|
|MediaTek|Wi-Fi, mobile connectivity|

Examples:

```
Realtek RTL8821CE  → Wi-Fi
Realtek RTL8111    → Ethernet
Intel AX200        → Wi-Fi
Qualcomm QCA9377   → Wi-Fi
```

## ⚙️ 4. Why is the chipset important?

> [!important] The chipset determines much of the hardware's capabilities and how it handles communication.

For example:

- 📡 Supported Wi-Fi standards.
- 🚀 Maximum theoretical data rates.
- 🔌 Hardware interfaces.
- 🔐 Supported security features.
- 🔄 Hardware acceleration and processing capabilities.
- 🧩 Compatibility with operating systems and drivers.

**Important:** A good chipset still needs a compatible driver to work correctly.

## 🐧 5. Driver → Kernel → Software

Each layer has a different responsibility.

|Layer|Responsibility|
|---|---|
|🧩 Chipset|Hardware processing|
|⚙️ Driver|Controls the hardware|
|🐧 Kernel|Manages hardware and system resources|
|💻 OS|Provides system services|
|📦 Software|Uses network functionality|

### Linux example

```bash
# Identify network hardware
lspci -nn

# Show USB network devices
lsusb

# Identify network interfaces
ip link

# Show loaded kernel modules
lsmod

# Inspect kernel messages
dmesg | grep -i network
```

Example of a Linux driver module:

```bash
modprobe r8169
```

`r8169` is a Linux kernel driver commonly used for Realtek Ethernet controllers.

## 🧠 6. The key concept

```
ANTENNA  = Captures electromagnetic waves
MODEM    = Modulates / demodulates signals
CHIPSET  = Processes and manages hardware communication
DRIVER   = Allows the OS to control the hardware
KERNEL   = Manages hardware and system resources
SOFTWARE = Uses the available functionality
```

> [!important] Remember The chipset is the bridge between the physical hardware and the computer's digital communication system. The driver makes that hardware usable by the operating system.


---

# 🔄 Network Communication Flow — Application to Hardware and Back

> [!abstract] Overview When an application sends data over a network, it travels through several software and hardware components before reaching the destination server. The receiving server processes the data and sends a response back through the reverse communication path.

## 📤 1. Sending Data — Outbound Flow

```
🖥️ APPLICATION
      ↓
⚙️ CPU
      ↓
🐧 OPERATING SYSTEM / KERNEL
      ↓
🔌 NETWORK DRIVER
      ↓
🧩 CHIPSET / PCIe BUS
      ↓
🌐 NETWORK INTERFACE CARD (NIC)
      ↓
📡 ETHERNET CABLE / WI-FI
      ↓
🌍 NETWORK / INTERNET
      ↓
🖥️ DESTINATION SERVER
```

|Component|Responsibility|
|---|---|
|Application|Generates network data (HTTP, DNS, etc.)|
|CPU|Executes application and networking instructions|
|Kernel|Handles networking, sockets, TCP/UDP and IP|
|Network Driver|Communicates with and controls the NIC|
|Chipset / PCIe|Provides the hardware communication path|
|NIC|Handles network transmission and frame processing|
|Cable / Wi-Fi|Physically transports network signals|
|Network|Routes traffic toward the destination|
|Server|Receives and processes the request|

## 📥 2. Receiving Data — Inbound Flow

The destination server processes the request and generates a response. The response travels back through the network:

```
🖥️ SERVER APPLICATION
      ↓
⚙️ SERVER KERNEL / CPU
      ↓
🌍 NETWORK / INTERNET
      ↓
📡 ETHERNET CABLE / WI-FI
      ↓
🌐 NETWORK INTERFACE CARD (NIC)
      ↓
🧩 PCIe BUS
      ↓
🔌 NETWORK DRIVER
      ↓
🐧 OPERATING SYSTEM / KERNEL
      ↓
⚙️ CPU
      ↓
🖥️ RECEIVING APPLICATION
```

## 🧠 3. Important Concepts

- **System Calls:** Applications request network services from the operating system through APIs and system calls.
- **Kernel:** Manages sockets, protocol processing, routing and packet transmission.
- **Driver:** Acts as the communication interface between the OS and network hardware.
- **DMA (Direct Memory Access):** Allows the NIC to transfer packet data to or from system memory with limited CPU involvement.
- **NIC:** Transmits and receives Ethernet frames.
- **Interrupts:** Notify the CPU that hardware events or received data need attention (although modern NICs also use polling mechanisms).

> [!important] Key Takeaway The application does not communicate directly with the network cable. Data passes through multiple software and hardware layers before becoming electrical, optical or radio signals.
> 
> 📤 **Application → CPU → Kernel → Driver → NIC → Network**
> 
> 📥 **Network → NIC → Driver → Kernel → CPU → Application**
