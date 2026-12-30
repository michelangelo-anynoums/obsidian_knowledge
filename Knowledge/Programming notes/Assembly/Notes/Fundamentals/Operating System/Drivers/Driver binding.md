# 🔗 Linux USB Driver Binding

> [!abstract] 💡 Concept Driver binding is the process of associating a detected USB device interface with a compatible kernel driver.

## 🔄 1. How It Works

```
USB Device Connected
        │
        ▼
   Enumeration
        │
        ▼
 Read Descriptors
        │
        ▼
 Identify Vendor / Product ID
        │
        ▼
   Driver Matching
        │
        ▼
    Driver Probe()
        │
        ▼
   Driver Bound
```

## 🧩 2. Driver ID Matching

A driver declares which USB devices it supports:

```c
static const struct usb_device_id my_ids[] = {
    { USB_DEVICE(0x1234, 0x5678) },
    { }
};

MODULE_DEVICE_TABLE(usb, my_ids);
```

- `idVendor` → Manufacturer identifier.
- `idProduct` → Product identifier.
- `usb_device_id` → Supported device IDs.

## ⚙️ 3. Binding a Driver

```c
static int my_probe(struct usb_interface *interface,
                    const struct usb_device_id *id)
{
    pr_info("USB device connected!\n");
    return 0;
}
```

When Linux finds a matching interface, it calls `probe()`.

```c
static void my_disconnect(struct usb_interface *interface)
{
    pr_info("USB device disconnected!\n");
}
```

When the device is removed, Linux calls `disconnect()`.

## 🔍 4. Check Driver Binding

```bash
# List USB devices
lsusb

# Inspect USB device tree and drivers
lsusb -t

# Inspect bound driver through sysfs
readlink /sys/bus/usb/devices/1-2:1.0/driver
```

Example:

```
../../../../bus/usb/drivers/usbhid
```

This means the USB interface is bound to the `usbhid` driver.

## 🎯 Key Takeaway

- **Enumeration** → Linux discovers and identifies the device.
- **Matching** → Linux searches for a compatible driver.
- **Binding** → Linux associates the driver with the interface.
- **Probe()** → Driver initializes the interface.
- **Disconnect()** → Driver handles device removal.

💡 **Remember:** USB drivers generally bind to USB interfaces, not directly to the entire USB device.

---
