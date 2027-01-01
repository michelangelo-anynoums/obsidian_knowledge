# 🌐 Networking & Wi-Fi Security

> [!abstract] 🎬 3D Networking Animation ![Watch video](https://www.youtube.com/watch?v=Lv8aTcYV_MI)

## 🔐 1. Wi-Fi Security

Wi-Fi security protects wireless networks through **authentication** (who can connect) and **encryption** (who can read the data).

### WPA Security Protocols

|Protocol|Security|Description|
|---|---|---|
|WEP|❌ Weak|First-generation security. Easily broken.|
|WPA|⚠️ Weak|Temporary replacement for WEP.|
|WPA2|🔒 Strong|Uses AES-CCMP encryption.|
|WPA3|🔒 Stronger|Uses SAE for improved authentication.|

### 🔄 4-Way Handshake (WPA/WPA2)

A process that allows the client and access point to establish and confirm encryption keys.

```
📱 Client
    ↕
📡 Access Point
    ↓
4-Way Handshake
    ↓
🔑 Session Keys Confirmed
    ↓
🔒 Encrypted Communication
```

**Key terms:**

- Authentication → Verifies network access.
- Encryption → Protects transmitted data.
- Session Key → Temporary key used to encrypt communication.

> [!tip] 💡 Remember Wi-Fi connects devices wirelessly. WPA2/WPA3 protect the communication.

### 🎥 Wi-Fi Learning

- [Wi-Fi Security Protocols Explained](https://www.youtube.com/watch?v=r_At4vSoVI4)
- [Every Router Feature Explained](https://www.youtube.com/watch?v=rjcMe9GxMmM)
- [Wi-Fi Generations Explained](https://www.youtube.com/watch?v=D_7OuxvKYLQ)

---

## 🖧 2. Network Devices

Network devices connect computers, manage traffic and allow communication between networks.

### 📡 Router

Connects different networks and forwards packets using IP addresses.

```
Internet 🌍
    |
  Router
    |
  Network
```

Example: Connects your home network to the Internet.


> [!question] *Types of routers:* ![Explained!](https://www.youtube.com/watch?v=hoc8iRmKnho)


### 🌐 Router Network Services

A quick guide to the main services and features found in a router.

#### 📡 1. DHCP — Dynamic Host Configuration Protocol

**Automatically assigns network settings to devices.**

Instead of configuring each device manually, DHCP does it automatically.

```
IP:      192.168.1.100
Gateway: 192.168.1.1
DNS:     8.8.8.8
```

💡 DHCP = Automatic IP configuration.

---

#### 🔀 2. NAT/PAT — Network Address Translation

**Allows multiple devices to share one public IP address.**

Example:

```
PC  → 192.168.1.10 ─┐
Phone → 192.168.1.11 ├── Router → Public IP
TV  → 192.168.1.12 ─┘
```

- NAT: Translates private IPs into public IPs.
- PAT: Uses different port numbers to distinguish connections.

💡 PAT is commonly used in home routers.

---

#### 🌍 3. DNS — Domain Name System

**Translates domain names into IP addresses.**

```bash
nslookup google.com
```

Example:

```bash
google.com → 142.250.x.x
```

Popular DNS servers:

```bash
Google:   8.8.8.8
Cloudflare: 1.1.1.1
```

💡 DNS = Internet phonebook.

---

#### 🔌 4. UPnP — Universal Plug and Play

**Allows devices and applications to automatically configure network connections.**

Example:

```
Gaming console
      ↓
     UPnP
      ↓
Router opens required port
```

Useful for:

- Online gaming.
- Applications requiring port forwarding.

⚠️ Can introduce security risks if enabled unnecessarily.

💡 UPnP = Automatic port configuration.

---

#### 🔄 5. DynDNS — Dynamic DNS

**Keeps a domain name pointing to your changing public IP address.**

Example:

```
Public IP changes:

85.10.20.30 → 91.20.30.40

myhome.ddns.net
       ↓
Updated automatically
```

Useful for accessing your home network remotely.

💡 DynDNS = Fixed name, changing IP.

---

#### 🚪 6. DMZ — Demilitarized Zone

**Separates an exposed network or device from the internal network.**

On home routers, DMZ often forwards unsolicited incoming traffic to one selected device.

Example:

```
          INTERNET
              |
           ROUTER
          /      \
      LAN        DMZ
       |          |
     PC        Server
```

💡 DMZ = Isolated or exposed network zone.

⚠️ A home-router DMZ host is NOT automatically protected from the internet.

---

#### ⏰ 7. NTP — Network Time Protocol

**Synchronises device clocks using time servers.**

Example:

```bash
timedatectl status
```

Common NTP server:

```
pool.ntp.org
```

Why does it matter?

- Correct timestamps.
- Accurate system logs.
- Certificate validation.

💡 NTP = Automatic clock synchronisation.

---

#### 🌐 8. ONT — Optical Network Terminal

**Converts the optical signal from fibre into an electrical network connection.**

Example:

```
FIBRE OPTIC
     |
     ▼
    ONT
     |
  Ethernet
     |
     ▼
   ROUTER
     |
     ▼
 INTERNET
```

💡 ONT = Fibre-optic signal converter.

---

#### 🧠 Quick Memory Table

|Term|Main function|
|---|---|
|DHCP|Assigns IP addresses|
|NAT/PAT|Translates network addresses|
|DNS|Resolves domain names|
|UPnP|Automatic port configuration|
|DynDNS|Updates domain-to-IP mapping|
|DMZ|Separates/exposes network devices|
|NTP|Synchronises time|
|ONT|Converts fibre-optic signals|

---


### 🔀 Switch

Connects multiple devices inside a LAN. Uses MAC addresses to forward Ethernet frames.

```
       Switch
      /  |  \
    PC  PC  Printer
```

Example: Connects computers in an office.

### 📡 Access Point (AP)

Provides wireless connectivity to a wired network.

```
Router ─── Access Point
                 )))
              📱 💻
```

Example: Allows phones and laptops to connect through Wi-Fi.

### 🔁 Repeater

Receives and retransmits a signal to extend network coverage.

```
Router ))) Repeater ))) Device
```

Example: Extends Wi-Fi into areas with weak signal.

### 🌉 Bridge

Connects two LAN segments and filters traffic using MAC addresses.

```
LAN 1 ─── Bridge ─── LAN 2
```

Example: Connects two sections of a local network.

### 🔌 Modem

Converts signals between your ISP's transmission system and your network connection.

```
ISP 🌍 ─── Modem ─── Router ─── Devices
```

Example: Provides the connection between your home network and your Internet provider.

### 🛡️ Firewall

Monitors and filters network traffic according to security rules.

```
Incoming Traffic
       |
    Firewall
       |
  Security Rules
       |
  Allow / Block
```

Example: Blocks unauthorized network connections.

### 📊 Network Device Summary

|Device|Main Function|
|---|---|
|Router|Connects different networks|
|Switch|Connects devices in a LAN|
|Access Point|Provides Wi-Fi|
|Repeater|Extends a signal|
|Bridge|Connects LAN segments|
|Modem|Connects to ISP transmission systems|
|Firewall|Filters network traffic|

### 🎥 Video Resources

- ![Network Devices — Part 1](https://www.youtube.com/watch?v=isqT9D2Q2Z0)
- ![Network Devices — Part 2](https://www.youtube.com/watch?v=5_GDs-SCYuo)
- ![Network Devices — Part 3](https://www.youtube.com/watch?v=PY0wzgstIZ4)

---

## 🌍 3. Network Technology

Network technology defines how devices communicate and exchange data.

### 📌 Essential Concepts

|Concept|Description|
|---|---|
|LAN|Local Area Network|
|WAN|Wide Area Network|
|WLAN|Wireless Local Area Network|
|IP Address|Identifies a device on an IP network|
|MAC Address|Identifies a network interface|
|DNS|Converts domain names into IP addresses|
|DHCP|Automatically assigns IP configuration|
|TCP|Reliable, connection-oriented communication|
|UDP|Connectionless communication with low overhead|
|HTTP/HTTPS|Protocols for web communication|

### 🔄 Example: Opening a Website

```
💻 Browser
    |
    v
DNS → Finds the server IP
    |
    v
Router → Forwards packets
    |
    v
Internet 🌍
    |
    v
Web Server
    |
    v
📄 Website Loaded
```

🎥 ![Network Technology Explained](https://www.youtube.com/watch?v=P2s4ErE7RvY)

---

## 🛡️ 4. Firewalls

A firewall controls network traffic using predefined security rules.

### Types of Firewalls

|Type|Description|
|---|---|
|Packet Filtering|Checks packet headers|
|Stateful|Tracks active connections|
|Proxy|Acts as an intermediary|
|Next-Generation (NGFW)|Adds advanced traffic inspection|

### 🔄 How It Works

```
Incoming / Outgoing Traffic
           |
           v
        Firewall
           |
           v
     Check Security Rules
           |
       ┌───┴───┐
       v       v
     ALLOW   BLOCK
       |       |
       v       v
    Network  Rejected
```

### 💻 Example: Firewall Rule

```
ALLOW TCP 443  → HTTPS
ALLOW TCP 80   → HTTP
BLOCK TCP 23   → Telnet
```

> [!tip] 💡 Remember A firewall controls which network traffic is allowed or denied.

🎥 ![Firewalls Explained](https://www.youtube.com/watch?v=cfGvkiqTWe8)

---

## 🔌 5. Network Cables

Network cables provide physical connections between devices.

### Main Cable Types

|Cable|Description|Common Use|
|---|---|---|
|UTP|Twisted copper pairs without shielding|Ethernet LAN|
|STP|Shielded twisted pairs|Noisier environments|
|Coaxial|Central conductor with shielding|Cable Internet|
|Fiber Optic|Transmits data using light|High-speed networks|

### 📌 Ethernet Cable Categories

|Category|Typical Maximum Speed|
|---|---|
|Cat5e|1 Gbps|
|Cat6|1 Gbps (up to 100 m)|
|Cat6a|10 Gbps|
|Cat8|25–40 Gbps (short distances)|

### 🔗 Fiber Optic Types

- **Single-Mode (SMF):** Long-distance communication.
- **Multi-Mode (MMF):** Shorter-distance communication.

### 🔌 Common Connectors

|Connector|Use|
|---|---|
|RJ45|Ethernet copper cables|
|LC|Fiber optic|
|SC|Fiber optic|
|BNC|Coaxial cables|

### 📡 Simple Network Example

```
Internet 🌍
     |
   Modem
     |
   Router
     |
   Switch
   /  |  \
 PC  PC  Printer
```

🎥 [Network Cables — Part 1](https://www.youtube.com/watch?v=Dzi9EJksZuc)

🎥 ![Network Cables — Part 2](https://www.youtube.com/watch?v=F9jUoj-T0kM)

🎥 [Network Cables — Part 3](https://www.youtube.com/watch?v=ktTtAQIvYkg)

---

## 🎯 Big Picture

A network combines physical hardware, wireless communication, protocols and security.

```
             🌍 INTERNET
                  |
               [Modem]
                  |
               [Router]
                  |
               [Switch]
              /       \
            PC         [Access Point]
                         )))
                       📱 💻

       🛡️ Firewall → Controls Traffic
       🔒 WPA2/WPA3 → Protects Wi-Fi
       🔌 Cables → Carry Data
       🌐 Protocols → Enable Communication
```

> [!success] 🧠 Key Takeaway
> 
> - Router → Connects networks.
> - Switch → Connects local devices.
> - Access Point → Provides wireless access.
> - Firewall → Filters traffic.
> - Protocols → Define communication.
> - Cables → Provide physical connectivity.
> - WPA2/WPA3 → Secure wireless communication.