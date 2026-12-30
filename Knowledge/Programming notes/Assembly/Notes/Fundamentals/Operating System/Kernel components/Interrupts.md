# ⚡ Linux Kernel Interrupts (IRQ)

> [!abstract] 💡 Concept An interrupt is a signal that tells the CPU that something needs attention.
> 
> Instead of constantly checking every device, the CPU can execute its current work and respond when an interrupt occurs.

## 1. 🔄 How an Interrupt Works

Example: Pressing a keyboard key.

```
Keyboard Key Pressed
        │
        ▼
Keyboard Controller
        │
        ▼
Hardware Interrupt (IRQ)
        │
        ▼
CPU Receives Interrupt
        │
        ▼
CPU Pauses Current Execution
        │
        ▼
Kernel Interrupt Handler (ISR)
        │
        ▼
Process Hardware Event
        │
        ▼
Resume Previous Execution
```

## 2. 🧠 What Happens Inside the CPU?

1. A device generates an interrupt.
2. CPU temporarily saves its execution context.
3. CPU identifies the interrupt handler.
4. Kernel executes the appropriate interrupt-handling code.
5. CPU restores its previous execution context.

## 3. ⚙️ Hard IRQ vs. SoftIRQ

Linux uses different mechanisms to handle interrupt-related work.

|Type|Purpose|
|---|---|
|Hard IRQ|Handles immediate hardware interrupt processing|
|SoftIRQ|Defers additional work to a later execution context|
|Workqueue|Executes deferred work in process context|

Example:

```
Hardware Interrupt
       │
       ▼
    Hard IRQ
       │
       ▼
   SoftIRQ
       │
       ▼
 Additional Processing
```

The hard interrupt handler should execute quickly. Longer operations can be deferred.

## 4. 🔍 Inspect Interrupts in Linux

```bash
# Display interrupt counters
cat /proc/interrupts

# Display softirq counters
cat /proc/softirqs

# Monitor kernel messages
sudo dmesg -w
```

Example `/proc/interrupts`:

```
           CPU0    CPU1
  1:        120       0   i8042
  8:          0      45   rtc0
 24:       1200     850   PCI-MSI
```

The numbers represent interrupt counts on each CPU.

## 🎯 Key Takeaway

- **Hardware** generates an interrupt.
- **CPU** receives and handles the interrupt entry.
- **Kernel** executes the registered interrupt handler.
- **Driver** processes the device event.
- **Deferred work** handles additional processing when necessary.

💡 **Remember:** Interrupts allow hardware devices to notify the CPU when they need attention, without requiring the CPU to continuously poll them.