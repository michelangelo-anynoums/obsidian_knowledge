# 🖥️ Computer Drivers

> [!abstract] What is a driver? A **device driver** is a small piece of software that allows the Operating System (OS) to communicate with hardware.

## ⚙️ How does it work?

The driver acts as a **translator** between software and hardware.

```
👤 User
   ↓
🪟 Application
   ↓
💻 Operating System
   ↓
⚙️ Device Driver
   ↓
🖨️ Hardware
```

**Example:** When you print a document:

1. You click `Print`.
2. Windows sends instructions to the printer driver.
3. The driver translates those instructions.
4. The printer receives and executes them.

## 🔌 Common types of drivers

|Driver|Controls|
|---|---|
|🎮 Graphics|GPU / Display|
|🔊 Audio|Speakers / Microphone|
|🌐 Network|Wi-Fi / Ethernet|
|🖨️ Printer|Printer|
|⌨️ Input|Keyboard / Mouse|
|💾 Storage|SSD / HDD|

## 💻 Windows: Driver commands

**List installed drivers:**

```
driverquery
```

**Display detailed driver information:**

```
driverquery /v
```

**Open Device Manager:**

```
devmgmt.msc
```

**Open Windows System Information:**

```
msinfo32
```

## 📦 Driver installation

Windows drivers can be installed through:

- Windows Update.
- Device Manager.
- Manufacturer websites (Intel, NVIDIA, AMD, etc.).

**Example:** Installing an NVIDIA graphics driver allows Windows and applications to communicate correctly with the GPU.

## ⚠️ Important concepts

- **Update:** Improves compatibility, performance or security.
- **Rollback:** Returns to a previous driver version.
- **Uninstall:** Removes the installed driver.
- **Plug and Play:** Windows automatically detects and configures compatible devices.

---

## 🎥 Video references

- [▶️ Video 1 – Computer Drivers](https://youtu.be/AMoLbfwhldA)
- [▶️ Video 2 – Understanding Drivers](https://www.youtube.com/watch?v=GpCqSP4v4c4&t=22s)

---

> [!tip] 💡 Remember **Hardware** is what you can touch.  
> **Software** is what you run.  
> **Drivers** allow both to communicate.