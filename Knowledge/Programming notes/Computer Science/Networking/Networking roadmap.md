# 🌐 Networking — Complete Roadmap

> [!abstract] Overview Networking is the communication between devices through interconnected systems. This roadmap covers the essential concepts, protocols, technologies, and tools — from beginner to advanced.

---

# 🧭 01. Networking Fundamentals

**Understand how networks work.**

- Network types: LAN, WAN, WLAN, MAN, PAN [[1. Network types]]
- Network topologies: Star, Mesh, Bus, Ring [[2. Network topologies]]
- Client / Server architecture [[3. Client and Server architecture]]
- Peer-to-Peer (P2P) [[4. Peer-to-Peer (P2P)]]
- Bandwidth, Latency, Throughput
- Packets, Frames, Segments
- Unicast, Broadcast, Multicast, Anycast
- Full-Duplex / Half-Duplex

📌 Key concepts:


```
Client → Network → Server
Data → Packets → Destination
```

# 🏗️ 02. Network Models

**Understand how network communication is organized.**

### OSI Model

|Layer|Name|Examples|
|---|---|---|
|7|Application|HTTP, DNS, FTP|
|6|Presentation|TLS, Encoding|
|5|Session|Session management|
|4|Transport|TCP, UDP|
|3|Network|IP, ICMP|
|2|Data Link|Ethernet, MAC|
|1|Physical|Cables, Signals|

### TCP/IP Model

|Layer|Examples|
|---|---|
|Application|HTTP, DNS, SSH|
|Transport|TCP, UDP|
|Internet|IPv4, IPv6|
|Network Access|Ethernet, Wi-Fi|

# 🔢 03. IP Addressing

**Understand how devices are identified.**

- IPv4 / IPv6
- MAC address
- Public / Private IP
- Static / Dynamic IP
- Loopback
- APIPA
- Subnetting
- CIDR
- Network ID / Host ID
- Default Gateway
- Broadcast Address

### Examples

```
IPv4: 192.168.1.10
IPv6: 2001:db8::1
Loopback: 127.0.0.1
Private: 192.168.1.0/24
CIDR: /24 = 255.255.255.0
```

### Private IPv4 Ranges

```
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```

# 🧮 04. Subnetting

**Divide networks into smaller networks.**

- Subnet Masks
- CIDR Notation
- Network Address
- Broadcast Address
- Usable Host Range
- VLSM
- Supernetting
- Route Summarization

Example:

```
IP:          192.168.1.10
Subnet Mask: 255.255.255.0
CIDR:        /24
Network:     192.168.1.0
Broadcast:   192.168.1.255
Hosts:       254 usable
```

# 🔌 05. Network Devices

**Know the hardware responsible for communication.**

|Device|Function|
|---|---|
|Router|Connects networks|
|Switch|Connects devices in a LAN|
|Hub|Broadcasts incoming signals|
|Bridge|Connects network segments|
|Repeater|Regenerates signals|
|Access Point|Provides wireless access|
|Modem|Connects to an ISP service|
|Firewall|Filters network traffic|
|Load Balancer|Distributes traffic|

# 🔄 06. Network Protocols

**Learn the rules that allow devices to communicate.**

### Transport

- TCP — Reliable, connection-oriented.
- UDP — Connectionless, low overhead.

### Application

- HTTP / HTTPS — Web communication.
- DNS — Domain name resolution.
- DHCP — Automatic IP configuration.
- FTP / SFTP — File transfers.
- SSH — Secure remote access.
- SMTP — Sending emails.
- IMAP / POP3 — Receiving emails.
- SNMP — Network monitoring.
- NTP — Time synchronization.

### Network

- IP — Addressing and routing.
- ICMP — Network diagnostics.
- ARP — IPv4 address-to-MAC resolution.
- NDP — IPv6 neighbor discovery.

### Important Ports

|Port|Protocol|
|---|---|
|20/21|FTP|
|22|SSH|
|23|Telnet|
|25|SMTP|
|53|DNS|
|67/68|DHCP|
|80|HTTP|
|110|POP3|
|123|NTP|
|143|IMAP|
|161|SNMP|
|443|HTTPS|
|445|SMB|
|3389|RDP|

# 🌍 07. DNS (Domain Name System)

**Translate domain names into IP addresses.**

Example:

```
google.com → 142.250.x.x
```

Topics:

- DNS Resolver
- Root Servers
- TLD Servers
- Authoritative DNS
- DNS Cache
- Forward / Reverse Lookup
- A / AAAA Records
- CNAME Records
- MX Records
- TXT Records
- NS Records
- PTR Records

Commands:

```bash
nslookup google.com
dig google.com
dig MX google.com
```

# 📡 08. DHCP

**Automatically assigns network configurations.**

DHCP DORA process:

```
Discover → Offer → Request → Acknowledge
```

Topics:

- DHCP Server
- DHCP Client
- Scope / Pool
- Lease Time
- Reservation
- DHCP Relay
- Static IP vs DHCP

# 🛣️ 09. Routing

**Understand how packets travel between networks.**

- Static Routing
- Dynamic Routing
- Default Route
- Routing Tables
- Next Hop
- Metrics
- Administrative Distance
- Inter-VLAN Routing
- NAT / PAT

### Routing Protocols

- RIP
- OSPF
- EIGRP
- IS-IS
- BGP

Example:

```bash
ip route
```

# 🔀 10. Switching

**Understand communication inside local networks.**

- MAC Addresses
- MAC Address Table
- VLANs
- Access Ports
- Trunk Ports
- 802.1Q
- STP (Spanning Tree Protocol)
- Link Aggregation
- Port Security
- PoE

Example:

```
VLAN 10 → Administration
VLAN 20 → Employees
VLAN 30 → Servers
```

# 📶 11. Wireless Networking

**Understand Wi-Fi and wireless communication.**

- WLAN
- IEEE 802.11
- Wi-Fi Standards
- 2.4 GHz / 5 GHz / 6 GHz
- SSID / BSSID
- Channels
- Access Points
- Roaming
- WPA2 / WPA3
- Wireless Encryption
- Mesh Wi-Fi

# 🔐 12. Network Security

**Protect networks, devices, and communication.**

- Firewalls
- ACLs
- VPN
- IDS / IPS
- Network Segmentation
- Zero Trust
- Authentication
- Authorization
- Encryption
- TLS / SSL
- IPsec
- Port Security
- Network Access Control (NAC)

### Security Protocols

```
HTTPS → Secure Web
SSH   → Secure Remote Access
IPsec → Network Layer Security
TLS   → Encrypted Communication
WPA3  → Wireless Security
```

# 🖥️ 13. Network Configuration

**Configure and inspect network interfaces.**

### Linux

```bash
ip addr
ip link
ip route
ip neigh
```

### Windows

```powershell
ipconfig /all
ipconfig /release
ipconfig /renew
route print
arp -a
```

### Cisco IOS

```
show ip interface brief
show running-config
show ip route
show vlan brief
show mac address-table
```

# 🧰 14. Network Troubleshooting

**Identify and diagnose connectivity problems.**

Essential tools:

|Tool|Purpose|
|---|---|
|ping|Test connectivity|
|traceroute|Trace network path|
|tracert|Windows route tracing|
|nslookup|DNS queries|
|dig|DNS analysis|
|ip / ipconfig|IP configuration|
|netstat|Network connections|
|ss|Socket information|
|arp|Neighbor information|
|tcpdump|Packet capture|
|Wireshark|Packet analysis|
|nmap|Network discovery and auditing|

### Examples

```bash
ping 8.8.8.8
traceroute google.com
nslookup google.com
ss -tulnp
```

# 📦 15. Packet Analysis

**Understand what happens to data during transmission.**

- Packet Structure
- Ethernet Frames
- IP Headers
- TCP Headers
- UDP Headers
- Three-Way Handshake
- TCP Flags
- MTU / MSS
- Fragmentation
- Encapsulation / Decapsulation
- Packet Capture

### TCP Three-Way Handshake

```
Client          Server
   |               |
   |---- SYN ----->|
   |<--- SYN-ACK --|
   |---- ACK ----->|
   |               |
   Connection Established
```

Tools:

- Wireshark
- tcpdump
- TShark

# 🏢 16. Enterprise Networking

**Understand networks used in organizations.**

- Network Architecture
- Core / Distribution / Access Layers
- VLAN Design
- Inter-VLAN Routing
- Redundancy
- High Availability
- Load Balancing
- Network Segmentation
- DMZ
- Site-to-Site Connectivity
- MPLS
- SD-WAN

# ☁️ 17. Cloud Networking

**Understand networking in cloud environments.**

- Virtual Networks
- VPC / VNet
- Subnets
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- Network ACLs
- VPN Gateways
- Peering
- Private Endpoints
- Load Balancers
- DNS in Cloud

Platforms:

- AWS
- Microsoft Azure
- Google Cloud

# 🐧 18. Linux Networking

**Understand networking from a Linux perspective.**

- Network Interfaces
- IP Configuration
- Routing
- DNS Configuration
- Firewall Management
- Network Namespaces
- Bridges
- Bonding
- VLAN Interfaces
- Socket Management

Important commands:

```bash
ip addr
ip route
ip link
ss -tulnp
nmcli
resolvectl
```

# ⚙️ 19. Network Automation

**Automate network configuration and management.**

- Python Networking
- REST APIs
- Ansible
- Netmiko
- NAPALM
- NETCONF
- RESTCONF
- Infrastructure as Code
- Configuration Management

Example — Python:

```python
import socket

host = "google.com"

ip = socket.gethostbyname(host)

print(ip)
```

# 🚀 20. Advanced Networking

**Explore advanced network architectures and technologies.**

- IPv6 Advanced Concepts
- BGP Advanced Concepts
- OSPF Advanced Concepts
- Multicast Routing
- QoS (Quality of Service)
- Traffic Engineering
- Anycast
- SDN (Software-Defined Networking)
- NFV (Network Functions Virtualization)
- Network Virtualization
- VXLAN
- EVPN
- MPLS
- Container Networking
- Kubernetes Networking
- Service Mesh
- High Availability

---
