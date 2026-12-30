# 🔌 Hardware Protocols

> [!abstract] What are hardware protocols? Hardware protocols are **rules that define how hardware components communicate**.
> 
> They specify how data is transmitted, received, and interpreted.

![](https://www.youtube.com/watch?v=2LaiScfoYGQ)
## ⚙️ How do they work?

Hardware devices need a common language to exchange data.

```
Device A  ────────►  Device B
         Data
```

A protocol defines:

- 📦 **Data:** What is being transmitted?
- ⏱️ **Timing:** When is data transmitted?
- 🔄 **Communication:** How do devices exchange data?
- ⚡ **Speed:** How fast can data travel?

## 🔗 Common Hardware Protocols

|Protocol|Main purpose|
|---|---|
|PCIe|High-speed component communication|
|USB|Connecting external devices|
|SATA|Connecting storage drives|
|NVMe|High-speed SSD communication|
|I²C|Communication between integrated circuits|
|SPI|Fast serial communication|
|UART|Serial communication between devices|

## 💻 Protocol Examples

### 1. PCIe 🚀

Used for high-speed connections between the CPU and components.

```
CPU ◄──── PCIe ────► GPU
                  NVMe SSD
```

- High bandwidth.
- Uses lanes (x1, x4, x8, x16).
- Commonly used by GPUs and NVMe SSDs.

### 2. USB 🔌

Used to connect peripherals.

```
PC ◄──── USB ────► Keyboard
                 Mouse
                 Flash Drive
```

- Supports different speeds.
- Carries data and power.

### 3. SATA 💾

Used to connect storage devices.

```
Motherboard ◄──── SATA ────► HDD / SSD
```

- Common in traditional HDDs and SATA SSDs.
- Serial data transmission.

### 4. I²C 🔄

Allows multiple integrated circuits to communicate using two wires.

```
SDA → Data
SCL → Clock
```

- Uses a shared communication bus.
- Common in sensors and microcontrollers.

### 5. SPI ⚡

Serial communication using separate data and clock lines.

```
MOSI → Controller to Device
MISO → Device to Controller
SCLK → Clock
CS   → Device Selection
```

- Fast communication.
- Common in embedded systems.

### 6. UART 📡

A simple asynchronous serial communication protocol.

```
TX → RX
RX ← TX
GND ─ GND
```

- No shared clock.
- Uses configured baud rates.
- Common in debugging and microcontrollers.

---

## 🧠 Important Distinction

Not all hardware protocols operate at the same level.

|Technology|What it defines|
|---|---|
|PCIe|High-speed device interconnection|
|USB|Peripheral communication|
|SATA|Storage interface|
|NVMe|Storage communication protocol|
|I²C / SPI|Chip-to-chip communication|
|UART|Serial data transmission|

> [!tip] Remember **PCIe connects components. USB connects peripherals. SATA connects storage. NVMe communicates with SSDs. I²C, SPI and UART connect electronic devices.**
