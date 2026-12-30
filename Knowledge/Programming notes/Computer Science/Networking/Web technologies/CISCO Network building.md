# 🌐 Cisco Networking — Building Virtual Networks

> [!abstract] 🎯 Goal Learn how to build, configure and connect virtual networks using **Cisco Packet Tracer** and basic Cisco IOS commands.

---

## 🖥️ 1. Cisco Packet Tracer

**Cisco Packet Tracer** is a network simulator. It allows you to build virtual networks without physical hardware.

📥 **Download:** [Cisco Packet Tracer](https://www.netacad.com/resources/lab-downloads)

🎓 **Course:** ![Cisco Networking Tutorial](https://youtu.be/sFck88rcl4s)

### Main devices

|Device|Purpose|
|---|---|
|🖥️ PC|End-user device|
|🔀 Switch|Connects devices in a LAN|
|🌐 Router|Connects different networks|
|📡 Server|Provides network services|
|🔌 Cable|Connects network devices|

---

## 🏗️ 2. Build Your First Network

Create a simple LAN:

```
PC0 ─────┐
         │
PC1 ─── Switch0
         │
PC2 ─────┘
```

### Configure IP addresses

Open each PC:

`Desktop → IP Configuration`

|Device|IP Address|Subnet Mask|
|---|---|---|
|PC0|192.168.1.10|255.255.255.0|
|PC1|192.168.1.11|255.255.255.0|
|PC2|192.168.1.12|255.255.255.0|

💡 All devices belong to the same network: `192.168.1.0/24`.

---

## ⌨️ 3. Basic Cisco CLI Commands

Click a switch or router → CLI.

### Enter configuration mode

```bash
enable
configure terminal
```

- `enable` → Enter privileged mode.
- `configure terminal` → Enter configuration mode.

### Configure device name

```bash
hostname SW1
```

### Configure passwords

```bash
enable secret cisco123
```

### Save configuration

```bash
end
write memory
```

---

## 🔀 4. Configure a Switch

Switches connect devices within a LAN.

```bash
enable
configure terminal

hostname SW1

interface fastEthernet 0/1
description Connection_to_PC0
no shutdown

exit
```

### Useful commands

```bash
show running-config
show interfaces status
show mac address-table
show vlan brief
```

💡 These commands help you inspect the switch configuration and connected devices.

---

## 🌐 5. Configure a Router

Routers connect different IP networks.

Example topology:

```
PC0 ── SW1 ── R1 ── SW2 ── PC1
```

### Network addressing

|Device|IP Address|
|---|---|
|PC0|192.168.1.10|
|R1 G0/0|192.168.1.1|
|R1 G0/1|192.168.2.1|
|PC1|192.168.2.10|

Subnet mask: `255.255.255.0`

### Router configuration

```bash
enable
configure terminal

hostname R1

interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown

exit

interface gigabitEthernet 0/1
ip address 192.168.2.1 255.255.255.0
no shutdown

end
write memory
```

💡 Each router interface connects to a different network.

Configure the PCs' default gateways:

- PC0 → `192.168.1.1`
- PC1 → `192.168.2.1`

---

## 🏷️ 6. VLAN — Virtual LAN

VLANs divide one physical switch into separate logical networks.

Example:

```
          SW1
        /     \
      PC0     PC1
     VLAN 10  VLAN 20
```

### Create VLANs

```bash
enable
configure terminal

vlan 10
name SALES

vlan 20
name IT
```

### Assign switch ports

```bash
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10

exit

interface fastEthernet 0/2
switchport mode access
switchport access vlan 20

end
```

### Verify VLANs

```bash
show vlan brief
```

💡 Devices in different VLANs need Layer 3 routing to communicate.

---

## 🔍 7. Test Your Network

Use the PC command prompt:

```bash
ping 192.168.1.11
```

**PING** tests connectivity between devices.

Other useful commands:

```bash
ipconfig
tracert 192.168.2.10
```

On Cisco devices:

```bash
show ip interface brief
show ip route
show running-config
```

---

## ⚡ 8. Essential Cisco Commands

|Command|Function|
|---|---|
|`enable`|Privileged mode|
|`configure terminal`|Configuration mode|
|`hostname R1`|Rename device|
|`interface g0/0`|Select interface|
|`ip address`|Configure IP|
|`no shutdown`|Enable interface|
|`shutdown`|Disable interface|
|`exit`|Go back one level|
|`end`|Exit configuration mode|
|`show ip interface brief`|Show interface status|
|`show running-config`|Show active configuration|
|`write memory`|Save configuration|
|`ping`|Test connectivity|

---

## 🧠 9. Networking Concepts to Remember

- **LAN:** Local Area Network.
- **WAN:** Wide Area Network.
- **IP:** Address identifying a network device.
- **Subnet Mask:** Defines the network and host portions of an IP address.
- **Gateway:** Router used to reach other networks.
- **VLAN:** Logical network separation.
- **DNS:** Translates domain names into IP addresses.
- **DHCP:** Automatically assigns IP addresses.
- **Routing:** Transfers packets between networks.
- **Switching:** Transfers frames within a local network.

---

> [!tip] 💡 Remember **Switch = Connect devices.**
> 
> **Router = Connect networks.**
> 
> **VLAN = Separate networks logically.**
> 
> **IP Address = Identify devices.**
> 
> **Ping = Test connectivity.**

