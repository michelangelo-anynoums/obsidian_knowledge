# 🌐 Network Interfaces

> [!abstract] What is a network interface? A network interface is a connection point that allows a device to communicate with a network.

## 🧩 1. Types of Interfaces

|Interface|Description|
|---|---|
|`lo`|Loopback (localhost)|
|`eth0`|Ethernet connection|
|`wlan0`|Wireless connection|
|`enp0s3`|Ethernet (modern naming)|
|`docker0`|Docker virtual interface|
|`tun0`|Virtual tunnel (VPN)|

## 🔍 2. View Network Interfaces

```bash
ip link
```

Lists all network interfaces.

```bash
ip addr
```

Displays interfaces, IP addresses and network details.

```bash
ip -br addr
```

Displays a short, readable summary.

## 📡 3. Interface Information

Example:

- `enp0s3` → Interface name.
- `UP` → Interface is enabled.
- `192.168.1.100` → IPv4 address.
- `/24` → Network prefix (subnet mask).
- `fe80::1234` → IPv6 address.

## ⚙️ 4. Enable / Disable Interfaces

Enable:

```bash
sudo ip link set enp0s3 up
```

Disable:

```bash
sudo ip link set enp0s3 down
```

Check status:

```bash
ip link show enp0s3
```

## 🏷️ 5. Assign an IP Address

```bash
sudo ip addr add 192.168.1.50/24 dev enp0s3
```

Remove an IP address:

```bash
sudo ip addr del 192.168.1.50/24 dev enp0s3
```

> [!warning] These changes are temporary and may disappear after reboot or network reconfiguration.

## 🔗 6. MAC Address

Every physical network interface normally has a MAC address.

```bash
ip link show enp0s3
```

Example:

```
link/ether 08:00:27:12:34:56
```

- `08:00:27:12:34:56` → MAC address.
- Used for communication at Layer 2 (Data Link).

## 🧪 7. Useful Commands

|Command|Purpose|
|---|---|
|`ip link`|List interfaces|
|`ip addr`|Show IP addresses|
|`ip route`|Show routing table|
|`ip neigh`|Show neighbour table|
|`ip -s link`|Show interface statistics|
|`ethtool enp0s3`|Show Ethernet information|
|`hostname -I`|Display local IP addresses|
