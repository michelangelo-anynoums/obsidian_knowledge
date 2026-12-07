# 🔌 USB Enumeration — How It Works

> [!abstract] 💡 Concept USB enumeration is the process through which the host detects a USB device, identifies it, assigns it an address, and loads the appropriate driver.

## 🔄 1. Enumeration Flow

```
USB Device Connected
        │
        ▼
   Port Detection
        │
        ▼
   Device Reset
        │
        ▼
 Get Device Descriptor
        │
        ▼
 Assign USB Address
        │
        ▼
 Read Configuration
        │
        ▼
 Select Configuration
        │
        ▼
   Load Driver
        │
        ▼
    Device Ready
```

## 🧠 2. What Happens?

|Step|Description|
|---|---|
|1. Detection|Host detects a connection.|
|2. Reset|USB port is reset.|
|3. Descriptor|Host reads device information.|
|4. Address|Host assigns a unique USB address.|
|5. Configuration|Host reads interfaces and endpoints.|
|6. Driver|Linux matches and loads a driver.|

## 🐧 3. Linux Kernel Example

The USB subsystem handles enumeration automatically.

**Check connected USB devices:**


```bash
lsusb
```

Example:


```
Bus 001 Device 004: ID 046d:c534 Logitech USB Receiver
```

**Display detailed descriptors:**

```bash
sudo lsusb -v -d 046d:c534
```

Example output:

```
Device Descriptor:
  bLength            18
  bDescriptorType     1
  bcdUSB           2.00
  idVendor        0x046d
  idProduct       0xc534
  bNumConfigurations  1
```

## ⚙️ 4. Linux Kernel Internals

Important kernel structures:

```c
struct usb_device;
struct usb_device_descriptor;
struct usb_interface;
struct usb_driver;
```

Their roles:

- `usb_device` → Represents the USB device.
- `usb_device_descriptor` → Stores device identification.
- `usb_interface` → Represents a device function.
- `usb_driver` → Implements driver functionality.

### Driver ID Matching

A Linux USB driver declares which devices it supports:

```c
static const struct usb_device_id my_ids[] = {
    { USB_DEVICE(0x1234, 0x5678) },
    { }
};

MODULE_DEVICE_TABLE(usb, my_ids);
```

### USB Driver Registration

```c
static struct usb_driver my_driver = {
    .name       = "my_usb_driver",
    .id_table   = my_ids,
    .probe      = my_probe,
    .disconnect = my_disconnect,
};

module_usb_driver(my_driver);
```

- `probe()` → Called when a matching interface is detected.
- `disconnect()` → Called when the device is disconnected.

## 🔍 5. Follow the Enumeration in Linux

Useful commands:

```bash
# List USB devices
lsusb

# Monitor kernel messages
sudo dmesg -w

# Inspect USB device tree
lsusb -t

# Inspect USB devices in sysfs
ls /sys/bus/usb/devices/
```

Example kernel messages:

```
usb 1-2: new high-speed USB device
usb 1-2: New USB device found
usb 1-2: Product: USB Device
usb 1-2: Manufacturer: Example
```

## 🎯 Key Takeaway

**USB Enumeration = Detect → Identify → Address → Configure → Bind Driver**

The USB host controls the enumeration process. Linux USB Core manages the device lifecycle, while individual USB drivers handle device-specific functionality.

## 📚 Reference

🎥 [USB Enumeration — Video Explanation](https://youtu.be/ekhf0KSQ29s)