# 🖥️ Motherboard

> [!abstract] 💡 What is a Motherboard? The **motherboard** is the main circuit board of a computer. It connects all hardware components and allows them to communicate.

![[motherboard-components-identified.png]]

🎥 **Video references:**

- ![Motherboard Components Explained](https://www.youtube.com/watch?v=jfKOl1W8Ml4)
- ![Every Computer Component Explained](https://youtu.be/VHhAZx4EvM8)
- [Important Motherboard Components](https://www.youtube.com/watch?v=rvwRprW9dOU)
- [Motherboard Form Factors](https://www.youtube.com/watch?v=S6oFTxss5mY)
- [Laptop brand advantages](https://www.youtube.com/watch?v=FeJR4HRPWwo)

## 1. 🔩 Main Components

![[motherboard-components-identified-2.png]]

|Component|Function|
|---|---|
|**CPU Socket**|Holds the processor (CPU)|
|**RAM Slots**|Hold RAM memory modules|
|**Chipset**|Manages communication and motherboard features|
|**PCIe Slots**|Connect expansion cards (GPU, sound, network)|
|**M.2 Slot**|Connects modern SSDs|
|**SATA Ports**|Connect HDDs and SATA SSDs|
|**Power Connectors**|Supply power to the motherboard and CPU|
|**BIOS / UEFI**|Initializes hardware and starts the boot process|
|**VRM**|Regulates and supplies power to the CPU|
|**I/O Ports**|Connect external devices (USB, HDMI, Ethernet)|
|**CMOS Battery**|Maintains the real-time clock and firmware settings|

## 2. 🧠 Chipset

> [!abstract] The **chipset** manages communication between the CPU and other motherboard components.

It determines supported features, such as:

- USB and SATA connectivity
- PCIe connectivity
- CPU and memory compatibility
- Expansion capabilities

## 3. 🔌 CPU Socket

The **CPU socket** is where the processor is installed.

> [!warning]  Compatibility The motherboard socket must match the CPU socket.

**Examples:**

```
AMD Ryzen 7000 → AM5
Intel Core 12th–14th Gen → LGA1700
```

## 4. 💾 RAM Slots

RAM slots hold the computer's memory modules.

```
2 × 8 GB RAM = 16 GB
4 × 8 GB RAM = 32 GB
```

> [!tip] 💡 Dual Channel Using two compatible RAM modules in the correct slots can enable dual-channel memory for increased memory bandwidth.

## 5. 💽 Storage Connectors

|Connector|Used for|
|---|---|
|**SATA**|HDDs and SATA SSDs|
|**M.2**|Compact SSDs, commonly NVMe|

```
SATA SSD → SATA Port
NVMe SSD → M.2 Slot
```

> [!important] Note Not every M.2 SSD uses NVMe. M.2 is a form factor; NVMe is a storage protocol.

## 6. 🎮 Expansion Slots (PCIe)

**PCIe (Peripheral Component Interconnect Express)** connects additional hardware to the motherboard.

Examples:

- 🎮 GPU → Graphics card
- 🌐 Network Card → Wi-Fi / Ethernet
- 🔊 Sound Card → Audio processing

Common PCIe sizes:

|Slot|Typical Use|
|---|---|
|PCIe x1|Network / Sound cards|
|PCIe x4|Expansion cards / SSDs|
|PCIe x8|Specialized expansion cards|
|PCIe x16|Graphics cards|

### 1. What is PCIe?

- **Topic:** Introduction to PCIe and how it works.
- **Video:** ![What is PCIe?](https://www.youtube.com/watch?v=V9eUEjhgxRE)

### 2. PCIe Generations

- **Topic:** Different PCIe versions and their differences.
- **Video:** [PCIe Versions](https://www.youtube.com/watch?v=2seZLR5nz8s)

## 7. 📐 Motherboard Form Factors

The **form factor** defines the motherboard's physical size, layout and mounting points.

|Form Factor|Size / Characteristics|
|---|---|
|**ATX**|Standard, more expansion slots|
|**Micro-ATX**|Smaller, fewer expansion slots|
|**Mini-ITX**|Compact, usually one PCIe slot|

## 🔄 How Everything Connects

```
             CPU
              ↕
        Motherboard
         /    |    \
       RAM  Storage  GPU
         \    |    /
          Chipset
              ↕
        I/O Devices
```

> [!quote] 💡 Remember **Motherboard = The communication hub connecting all computer hardware.**

---

## 🧠 Quick Summary

| Component   | Remember                                  |
| ----------- | ----------------------------------------- |
| Motherboard | Connects all hardware                     |
| Chipset     | Manages communication and features        |
| CPU Socket  | Holds the CPU                             |
| RAM Slots   | Hold system memory                        |
| M.2 / SATA  | Storage connections                       |
| PCIe        | Expansion connections                     |
| VRM         | Regulates CPU power                       |
| BIOS / UEFI | Initializes hardware and boots the system |
| Form Factor | Defines motherboard size                  |

---
