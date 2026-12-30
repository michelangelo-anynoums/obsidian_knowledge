# 🖥️ CPU — Central Processing Unit

> [!abstract] **The brain of the computer** The CPU executes instructions, performs calculations and coordinates the work of other computer components.

![[cpu-image-example-2.png|698]]

## 🎬 Learning Resources

- [How Does a CPU Work?](https://www.youtube.com/watch?v=16zrEPOsIcI)
- [Processing Units: GPU, NPU, TPU, etc.](https://www.youtube.com/watch?v=lnppiYIobq4)
- [Understanding Different Processing Units](https://www.youtube.com/watch?v=MUWAbpg1xLo)
- [Types of registers in CPU](https://www.youtube.com/watch?v=MQS4Iphnm9I)
- [CPU manufacturing process](https://www.youtube.com/watch?v=jfC31fcm2CM)

---

## 🧩 1. From Software to Hardware

> [!important] A program travels through several layers before becoming physical electrical operations.

![[cpu-architecure-levels.png|599]]

|Layer|What it does|
|---|---|
|🖥️ Application|Software the user interacts with|
|🧠 Algorithm|Instructions to solve a problem|
|💻 Programming Language|Human-readable code (C, Python)|
|⚙️ Assembly|Low-level CPU instructions|
|0️⃣ Machine Code|Binary instructions (0s and 1s)|
|📖 ISA|Defines the CPU's supported instructions|
|🔧 Microarchitecture|How the CPU implements those instructions|
|🔲 Logic Gates|Perform basic logical operations|
|⚡ Transistors|Electronic switches that build logic gates|

**Example — the journey of an instruction:**


```python
result = 5 + 3
```

```asm
ADD R1, R2, R3
```

```text
Machine code → Binary instructions
               ↓
          CPU decodes
               ↓
          ALU calculates
               ↓
          Result = 8
```

> [!tip] Important distinction **ISA** = What a CPU can do. **Microarchitecture** = How the CPU does it.

---

## ⚙️ 2. CPU Architecture


![[cpu-architecture-each-block-explained.png|588]]

> [!abstract] A modern CPU contains several specialized components working together.

|Component|Function|
|---|---|
|🧠 Control Unit|Coordinates instruction execution|
|➕ ALU|Performs arithmetic and logic|
|📦 Registers|Hold data currently being processed|
|⚡ Cache|Stores frequently needed data|
|🎮 GPU|Handles graphics and parallel workloads|
|🎬 Media Engine|Accelerates video encoding/decoding|
|🔗 Memory Controller|Manages communication with RAM|

### 🔄 Instruction Cycle

The CPU repeatedly follows three fundamental steps:

```text
FETCH → DECODE → EXECUTE
  ↑                  |
  └──────────────────┘
```

1. **Fetch:** Retrieve an instruction from memory.
2. **Decode:** Understand what the instruction means.
3. **Execute:** Perform the operation.

---

## 🧠 3. CPU Core Components

### Cores

A **core** is an independent processing unit capable of executing instructions.

```text
CPU
├── Core 1
├── Core 2
├── Core 3
└── Core 4
```

> [!important] More cores allow more tasks to execute concurrently.

Modern CPUs may have different core types:

- ⚡ **Performance cores (P-cores):** Handle demanding workloads.
- 🔋 **Efficiency cores (E-cores):** Handle lighter workloads efficiently.

### Threads

A **thread** is a sequence of instructions that a CPU can execute.

```
8 Cores / 16 Threads
```

With simultaneous multithreading (SMT), one physical core can manage multiple hardware threads.

> Threads are not physical cores. More threads do not automatically mean twice the performance.

### Clock Speed

Measures how many clock cycles a CPU performs per second.

```
3.5 GHz = 3.5 billion cycles/second
```

> [!warning] Higher clock speeds can improve performance, but architecture, core count and workload also matter.

### Cache Memory

Small, extremely fast memory located inside or close to CPU cores.

|Cache|Characteristics|
|---|---|
|L1|Smallest and fastest|
|L2|Larger, slightly slower|
|L3|Larger, often shared between cores|

```
CPU Core
   ↓
  L1 Cache
   ↓
  L2 Cache
   ↓
  L3 Cache
   ↓
   RAM
```

The closer the data is to the core, the faster it can generally be accessed.

---

## 🚀 4. Different Processing Units

Not every processor is designed for the same workload.

|Processor|Main purpose|
|---|---|
|🧠 CPU|General-purpose computing|
|🎮 GPU|Parallel processing and graphics|
|🤖 NPU|AI inference and neural networks|
|🧮 TPU|Specialized tensor operations for AI|
|📡 DSP|Digital signal processing|

**Example:**

```
CPU → Runs the application
GPU → Renders 3D graphics
NPU → Accelerates AI features
TPU → Accelerates machine learning workloads
```

### Integrated Graphics (iGPU)

A graphics processor integrated into the CPU package or processor chip.

- No separate graphics card required.
- Uses system memory (RAM).
- Suitable for everyday graphics, video and lighter gaming.

### Dedicated Graphics (dGPU)

A separate graphics processor with its own video memory (VRAM).

- Higher graphics performance.
- Dedicated memory.
- Common in gaming, rendering and AI workloads.

---

## 🏭 5. CPU Manufacturing & Physical Structure

A CPU is a silicon chip containing billions of microscopic transistors.

![[cpu-transistors-architecture-inside.png|550]]

Its internal structure is divided into functional areas:

- **CPU cores:** Execute instructions.
- **Cache:** Stores frequently accessed data.
- **GPU cores:** Process graphics.
- **Media engine:** Accelerates video tasks.
- **Interconnect:** Connects internal components.

### From Transistors to a CPU

```
Transistors
    ↓
Logic Gates
    ↓
Logic Circuits
    ↓
Functional Units
    ↓
CPU Architecture
    ↓
Complete Processor
```

A transistor acts like a tiny electronic switch, controlling electrical signals to represent binary states.

---

## 🏷️ 6. Popular CPU Families

### Intel

- Core i3 — Entry-level.
- Core i5 — Mid-range.
- Core i7 — High-performance.
- Core i9 — High-end.

### AMD

- Ryzen 3 — Entry-level.
- Ryzen 5 — Mid-range.
- Ryzen 7 — High-performance.
- Ryzen 9 — High-end.

> [!note] Remember Model names alone don't determine performance. Generation, architecture, core configuration and power limits matter too.

---

## 💡 Key Takeaway


```
APPLICATION
    ↓
PROGRAMMING LANGUAGE
    ↓
MACHINE CODE
    ↓
ISA
    ↓
MICROARCHITECTURE
    ↓
LOGIC GATES
    ↓
TRANSISTORS
    ↓
ELECTRICAL OPERATIONS
```

**The CPU transforms software instructions into physical operations through billions of coordinated transistors.**