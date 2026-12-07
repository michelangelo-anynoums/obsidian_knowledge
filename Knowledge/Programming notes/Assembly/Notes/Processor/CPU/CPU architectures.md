# 🖥️ CPU Architectures

> [!abstract] **The big picture** CPU architecture defines how a processor understands and executes instructions. Different architectures offer different approaches to performance, compatibility and power efficiency.

![[Pasted image 20261205201627.png|600]]

## 🎬 Learning Resources

- [CPU Architectures Explained](https://www.youtube.com/watch?v=6tbNew87fZU)
- [Types of CPUs Explained](https://www.youtube.com/watch?v=SSugEblOGTs)
- [Types of instruction set](https://www.youtube.com/watch?v=C32k_K0CMos)

---

## 🧠 1. Processor Types

### CPU (Central Processing Unit)

The main processing unit that executes instructions and performs calculations.

- **Cores:** Execute instructions.
- **Registers:** Store immediate data.
- **Cache:** Store frequently accessed data.
- **Execution units:** Perform operations.

### Microprocessor

A CPU implemented on a single integrated circuit (chip).

```
Computer → Motherboard → CPU Chip
```

Used in desktops, laptops and servers.

### Microcontroller (MCU)

A complete small computer on a single chip.

```
┌─────────────────────┐
│   MICROCONTROLLER   │
│                     │
│  CPU + RAM + Flash  │
│                     │
│  GPIO | Timers      │
│  UART | SPI | I²C   │
└─────────────────────┘
```

Used in embedded systems, cars, sensors and appliances.

> [!tip] Remember **Microprocessor = CPU on a chip.**  
> **Microcontroller = CPU + Memory + Peripherals.**

---

## 📖 2. ISA — Instruction Set Architecture

> [!abstract] The **ISA** defines the instructions a processor understands. It acts as the interface between software and hardware.

Examples:

- **x86-64** — Intel and AMD processors.
- **ARM / AArch64** — Smartphones, laptops and servers.
- **RISC-V** — Open-standard instruction set architecture.

### RISC vs CISC

Two approaches to designing instruction sets:

|RISC|CISC|
|---|---|
|Simpler, regular instructions|More complex instructions|
|Often fixed-length instructions|Often variable-length instructions|
|Load/store architecture|Memory operations can be part of instructions|
|ARM, RISC-V|x86|

> [!important] Important distinction **RISC** = Reduced Instruction Set Computer. **CISC** = Complex Instruction Set Computer.
> 
> Modern processors can use sophisticated internal techniques regardless of their ISA design philosophy.

---

## ⚙️ 3. Main CPU Architectures

### 🦾 ARM

A family of processor architectures based on **RISC principles.**

- Power-efficient designs.
- Common in smartphones and tablets.
- Also used in laptops, servers and embedded systems.

```
ARM
├── AArch32 (32-bit)
└── AArch64 (64-bit)
```

### 💻 x86

A processor architecture family originating with Intel's 8086.

- Widely used in desktop PCs and laptops.
- Supported by Intel and AMD processors.
- Based on **CISC principles.**

```
x86
└── x86-64 (64-bit)
```

### 🔓 RISC-V

An open-standard **RISC instruction set architecture.**

- Open specification.
- Extensible instruction set.
- Used in embedded systems, research and processors.

---

## 🔢 4. 32-bit vs 64-bit

Describes the architecture's data and addressing capabilities, including register widths.

|Feature|32-bit|64-bit|
|---|---|---|
|Register width|32 bits|64 bits|
|Theoretical address space|4 GB|16 EiB|
|Modern computers|Older systems|Standard|

### Memory Addressing

```
32-bit → 2³² addresses
       → 4 GB address space

64-bit → 2⁶⁴ addresses
       → 16 EiB address space
```

Actual usable memory depends on the processor, operating system and implemented address width.

---

## 🔌 5. Chipset

> [!abstract] The **chipset** provides communication and connectivity between the CPU and other motherboard components.

Historically, it was divided into two parts:

```
        CPU
         │
    Northbridge
      /     \
    RAM     GPU
         │
    Southbridge
         │
    USB / SATA / Audio
```

> [!warning] Modern CPUs integrate many Northbridge functions. The motherboard chipset mainly provides additional I/O connectivity.

---

## 🧩 6. How Everything Fits Together

```
              COMPUTER
                 │
       ┌─────────┴─────────┐
       │                   │
      CPU              Peripherals
       │
       ├── ISA
       │    ├── x86-64
       │    ├── ARM
       │    └── RISC-V
       │
       └── Microarchitecture
            ├── Cores
            ├── Cache
            ├── Registers
            └── Execution Units
```

## 💡 Quick Summary

|Term|Meaning|
|---|---|
|**CPU**|Executes instructions|
|**Microprocessor**|CPU implemented on a chip|
|**Microcontroller**|CPU + Memory + Peripherals|
|**ISA**|Instructions understood by a CPU|
|**RISC**|Reduced instruction set philosophy|
|**CISC**|Complex instruction set philosophy|
|**ARM**|RISC-based architecture family|
|**x86**|CISC-based architecture family|
|**RISC-V**|Open-standard RISC architecture|
|**Chipset**|Provides motherboard connectivity|
|**32/64-bit**|Architecture data and addressing characteristics|

> [!success] Key takeaway **ISA defines what the processor understands. Microarchitecture defines how the processor executes it.**