![[Pasted image 20261019062453.png|648]]

# 🌐 OSI Model — Network Communication & Encapsulation

> [!abstract] Overview The **OSI (Open Systems Interconnection) model** is a conceptual framework that explains how data travels between devices over a network.
> 
> It divides network communication into **7 layers**, each responsible for a specific function. These layers work together to provide communication between applications running on different devices.
> 
> One of the most important concepts in networking is **encapsulation**: the process of wrapping data with protocol information as it moves down the OSI layers.

---

## 🧱 1. The Seven OSI Layers

|Layer|Name|Main Function|Examples|PDU|
|---|---|---|---|---|
|7|**Application**|Provides network services to applications|HTTP, DNS, SMTP|Data|
|6|**Presentation**|Data formatting, encoding, encryption, compression|TLS, UTF-8, JPEG|Data|
|5|**Session**|Establishes, manages, and terminates communication sessions|Session management|Data|
|4|**Transport**|End-to-end communication, reliability, segmentation, ports|TCP, UDP|Segment / Datagram|
|3|**Network**|Logical addressing and routing between networks|IPv4, IPv6, Routers|Packet|
|2|**Data Link**|Local delivery, MAC addressing, framing, error detection|Ethernet, Wi-Fi, Switches|Frame|
|1|**Physical**|Transmits raw bits through physical media|Cables, Fiber, Radio|Bits|

> [!tip] 🧠 Memorization Trick From Layer 7 down to Layer 1:
> 
> **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.
> 
> - L7 — Application
> - L6 — Presentation
> - L5 — Session
> - L4 — Transport
> - L3 — Network
> - L2 — Data Link
> - L1 — Physical

### ⚡ Quick Layer Identification

|Layer|Remember|
|---|---|
|L7|Application protocols|
|L6|Data representation and encryption|
|L5|Sessions|
|L4|TCP/UDP and port numbers|
|L3|IP addresses and routing|
|L2|MAC addresses and frames|
|L1|Signals and bits|

---

# 📦 2. Encapsulation — How Data Travels Through the OSI Model

> [!important] Core Concept **Encapsulation** is the process of adding protocol-specific information (headers and sometimes trailers) to data as it moves from higher OSI layers to lower layers.
> 
> Each layer adds information required by its corresponding protocol to deliver the data correctly.

Imagine sending a letter:

- You write the message.
- Put it inside an envelope.
- Add an address.
- Place the envelope inside a delivery package.
- The postal service transports it.

Network encapsulation works in a similar way.

## 🔄 2.1 Encapsulation Process

When your computer sends data, it travels down the OSI model:

```
          SENDING DEVICE
                 │
                 ▼
     ┌─────────────────────┐
     │ L7-L5               │
     │ Application Data   │
     └─────────────────────┘
                 │
                 ▼
     ┌─────────────────────┐
     │ L4                  │
     │ TCP / UDP Header    │
     │ + Data              │
     └─────────────────────┘
                 │
                 ▼
     ┌─────────────────────┐
     │ L3                  │
     │ IP Header           │
     │ + Transport Data    │
     └─────────────────────┘
                 │
                 ▼
     ┌─────────────────────┐
     │ L2                  │
     │ Ethernet Header     │
     │ + IP Packet         │
     │ + Frame Trailer     │
     └─────────────────────┘
                 │
                 ▼
     ┌─────────────────────┐
     │ L1                  │
     │ Bits / Signals      │
     └─────────────────────┘
                 │
                 ▼
           NETWORK MEDIA
```

### 🧩 What gets added at each layer?

|Layer|Encapsulation action|Resulting PDU|
|---|---|---|
|L7|Creates application data|Data|
|L6|Formats, encodes or encrypts data|Data|
|L5|Manages session-related information|Data|
|L4|Adds TCP or UDP header (ports, control information, etc.)|Segment / Datagram|
|L3|Adds IP header (source and destination IP addresses)|Packet|
|L2|Adds MAC header and frame trailer (FCS)|Frame|
|L1|Converts the frame into bits and signals|Bits|

> [!note] Important Not every OSI layer necessarily adds a separate header. Layers 5–7 are often combined in real-world protocol implementations. The table describes the conceptual OSI model.

---

## 🏷️ 2.2 Understanding the Network PDUs

A **PDU (Protocol Data Unit)** is the unit of data exchanged or handled at a particular networking layer.

The name changes depending on the layer.

### 📄 L7–L5: Data

- Contains application information.
- May represent an HTTP request, DNS query, email, etc.
- Presentation and session functions may transform or manage this information.

**Example:** An HTTP GET request.

### 🚚 L4: Segment (TCP) / Datagram (UDP)

The transport layer adds a header containing information such as:

- Source port.
- Destination port.
- Sequence and acknowledgment numbers (TCP).
- Control flags (TCP).
- Checksum.

**Purpose:**

- Identifies the sending and receiving application endpoints.
- Provides reliable, ordered delivery when using TCP.
- Supports connectionless transport with UDP.

**Example:** A TCP segment containing an HTTP request.

> [!tip] TCP vs UDP
> 
> - **TCP:** Connection-oriented, reliable, ordered byte stream.
> - **UDP:** Connectionless datagram transport without built-in delivery guarantees.

### 🌍 L3: Packet (IP Packet)

The network layer adds an IP header containing:

- Source IP address.
- Destination IP address.
- TTL (IPv4) / Hop Limit (IPv6).
- Protocol information (IPv4) / Next Header (IPv6).
- Other routing and packet-handling information.

**Purpose:**

- Identifies source and destination hosts.
- Allows routers to forward packets between different networks.
- Enables logical addressing.

**Example:** An IPv4 packet carrying a TCP segment.

> [!important] IP addressing vs MAC addressing
> 
> - IP addresses identify logical network endpoints.
> - MAC addresses identify interfaces at the local link layer.
> 
> IP addresses are used for routing across networks, while MAC addresses are used for delivery over an individual link.

### 🔗 L2: Frame (Ethernet / Wi-Fi)

The data link layer encapsulates the IP packet inside a frame.

An Ethernet frame typically contains:

**Ethernet Header:**

- Destination MAC address.
- Source MAC address.
- EtherType (identifies the encapsulated protocol, such as IPv4 or IPv6).

**Payload:**

- The IP packet.

**Ethernet Trailer:**

- Frame Check Sequence (FCS), used for error detection.

**Purpose:**

- Delivers data across the local network link.
- Identifies local source and destination interfaces.
- Detects frame corruption.

**Example:** An Ethernet frame carrying an IPv4 packet.

> [!warning] MAC addresses change across network hops When a packet passes through a router, the Layer 2 frame is removed and a new frame is created for the next link.
> 
> The IP packet is generally forwarded with its source and destination IP addresses preserved, although some mechanisms (such as NAT) can modify them.

### ⚡ L1: Bits

At the physical layer:

- Frames are represented as bits.
- Bits are encoded into physical signals.
- Signals travel through copper cables, fiber-optic cables or wireless radio waves.

**Examples:**

- Electrical signals over Ethernet cables.
- Light pulses over fiber.
- Radio waves over Wi-Fi.

**Purpose:** Physically transmit information from one device to another.

---

# 🔄 3. Decapsulation — Receiving Data

> [!abstract] Definition **Decapsulation** is the reverse process of encapsulation.
> 
> When a device receives network traffic, each layer processes and removes its corresponding protocol information before passing the remaining payload to the layer above.

### 📥 Decapsulation Flow

```
             RECEIVING DEVICE
                     │
                     ▼
          ┌───────────────────┐
          │ L1 — BITS         │
          │ Receive signals   │
          └───────────────────┘
                     │
                     ▼
          ┌───────────────────┐
          │ L2 — FRAME        │
          │ Process MAC       │
          │ Header and FCS    │
          │ Remove L2 wrapper │
          └───────────────────┘
                     │
                     ▼
          ┌───────────────────┐
          │ L3 — PACKET       │
          │ Process IP Header │
          │ Remove IP wrapper │
          └───────────────────┘
                     │
                     ▼
          ┌───────────────────┐
          │ L4 — SEGMENT      │
          │ Process TCP/UDP   │
          │ Header            │
          └───────────────────┘
                     │
                     ▼
          ┌───────────────────┐
          │ L5-L7 — DATA      │
          │ Deliver data to   │
          │ the application   │
          └───────────────────┘
                     │
                     ▼
              APPLICATION
```

### 🧩 What happens at each layer?

|Layer|Receiving process|
|---|---|
|L1|Receives signals and reconstructs bits|
|L2|Checks the frame, processes MAC information and FCS|
|L3|Processes the IP header and determines the destination|
|L4|Processes TCP/UDP information and delivers data to the appropriate socket|
|L5|Handles session-related functions where applicable|
|L6|Decrypts or decodes data where applicable|
|L7|Delivers application data to the appropriate service|

> [!tip] Remember **Encapsulation:** Headers and trailers are added as data moves down.
> 
> **Decapsulation:** Protocol information is processed as data moves up.

---

# 📦 4. Encapsulation vs Decapsulation — Complete Overview

|Layer|PDU|Encapsulation|Decapsulation|
|---|---|---|---|
|L7|Data|Application creates data|Application receives data|
|L6|Data|Formats / encrypts data|Decodes / decrypts data|
|L5|Data|Manages session|Handles session|
|L4|Segment / Datagram|Adds TCP/UDP header|Processes TCP/UDP header|
|L3|Packet|Adds IP header|Processes IP header|
|L2|Frame|Adds MAC header and FCS|Checks and processes frame|
|L1|Bits|Converts data into signals|Converts signals into bits|

### 🧠 The PDU Naming Sequence

```
DATA
  ↓
SEGMENT (TCP) / DATAGRAM (UDP)
  ↓
PACKET (IP)
  ↓
FRAME (Ethernet / Wi-Fi)
  ↓
BITS
```

> [!success] Key takeaway **Data → Segment → Packet → Frame → Bits**
> 
> This is the most important sequence to remember when studying network encapsulation.

---

# 🌍 5. Real-World Example — Opening a Website

Imagine opening:

`https://example.com`

Your computer sends a request to the web server.

### 📤 Sending Side — Encapsulation

1. **L7 — Application:** The browser creates an HTTP request.
2. **L6 — Presentation:** Data representation and encryption are handled. HTTPS commonly uses TLS for encryption.
3. **L5 — Session:** Communication session functions are handled by the relevant protocols and application mechanisms.
4. **L4 — Transport:** TCP carries HTTP/1.1 or HTTP/2 traffic. HTTP/3 uses QUIC over UDP.
5. **L3 — Network:** IP adds source and destination IP addresses.
6. **L2 — Data Link:** Ethernet or Wi-Fi encapsulates the IP packet into a frame using local link addressing.
7. **L1 — Physical:** The frame is transmitted as electrical, optical or radio signals.

### 📥 Receiving Side — Decapsulation

The web server receives the traffic and processes it in reverse:

1. **L1:** Receives physical signals.
2. **L2:** Processes the frame and checks its integrity.
3. **L3:** Processes the IP packet.
4. **L4:** Processes the TCP segment or UDP datagram.
5. **L5–L7:** Relevant application and protocol functions process the request.

The server then generates a response and sends it back through its own encapsulation process.

> [!info] Real-world clarification The OSI model is a conceptual framework. Modern networking generally uses the TCP/IP protocol suite. Some OSI layers are combined or implemented by the same protocols or software components.
> 
> Also, HTTPS does not mean encryption is a separate, universal Layer 6 operation. TLS is commonly implemented above TCP, while QUIC integrates transport and security functions over UDP.

---

# 🛜 6. Important Networking Concepts

### 🏷️ MAC Address

- Operates at Layer 2.
- Identifies a network interface on a local link.
- Commonly represented as six hexadecimal bytes.
- Example: `00:1A:2B:3C:4D:5E`.

### 🌐 IP Address

- Operates at Layer 3.
- Provides logical addressing.
- Enables communication between different networks.
- Examples:
    - IPv4: `192.168.1.10`
    - IPv6: `2001:db8::1`

### 🚪 Port Number

- Operates at Layer 4.
- Identifies an application endpoint.
- Examples:
    - HTTP: `80`
    - HTTPS: `443`
    - SSH: `22`
    - DNS: `53`

### 🔀 Switch vs Router

|Device|OSI Layer|Main Function|
|---|---|---|
|Hub|L1|Repeats incoming signals|
|Switch|L2|Forwards frames using MAC addresses|
|Router|L3|Forwards packets using IP addresses|
|Firewall|L3–L7 (depending on type)|Filters network traffic|

> [!note] Important These are simplified classifications. Modern switches, routers and firewalls may operate across multiple layers.

---

# 🛠️ 7. Useful Linux Commands

### Layer 1 & 2 — Network Interfaces

```bash
# Display network interfaces
ip link show

# Display interface details and MAC addresses
ip -br link

# Display interface statistics
ip -s link
```

### Layer 3 — IP Addresses & Routing

```bash
# Display IP addresses
ip addr show

# Display routing table
ip route

# Display IPv6 routing table
ip -6 route

# Test connectivity
ping -c 4 8.8.8.8

# Trace the network path
traceroute example.com
```

### Layer 4 — Ports & Connections

```bash
# Show listening TCP and UDP sockets
ss -tuln

# Show established connections
ss -tun

# Show processes using network sockets
ss -tulnp
```

### Packet Inspection — Wireshark / tcpdump

```bash
# Capture traffic on all interfaces
sudo tcpdump -i any

# Capture TCP traffic
sudo tcpdump -i any tcp

# Capture DNS traffic
sudo tcpdump -i any port 53

# Capture HTTPS traffic
sudo tcpdump -i any port 443

# Display packets in hexadecimal and ASCII
sudo tcpdump -i any -XX

# Save captured packets to a PCAP file
sudo tcpdump -i any -w capture.pcap
```

> [!tip] 🔍 Wireshark Wireshark is especially useful for understanding encapsulation.
> 
> When inspecting a packet, expand the protocol sections to see:
> 
> - Ethernet II — Layer 2
> - Internet Protocol — Layer 3
> - TCP / UDP — Layer 4
> - HTTP / DNS / TLS — Application-related protocols
> 
> This allows you to inspect how headers are nested inside one another.

---

# 🎯 8. Final Summary — What You Must Remember

|Concept|Meaning|
|---|---|
|Encapsulation|Adding protocol information to data|
|Decapsulation|Processing and removing protocol information|
|PDU|Protocol Data Unit|
|Segment|TCP transport-layer PDU|
|Datagram|UDP transport-layer PDU|
|Packet|Network-layer PDU|
|Frame|Data-link-layer PDU|
|Bits|Physical-layer representation|
|Header|Protocol information generally added before payload|
|Trailer|Protocol information added after payload|

> [!success] 🧠 The Golden Rule
> 
> - **L4 = Ports**
> - **L3 = IP addresses**
> - **L2 = MAC addresses**
> - **L1 = Bits and signals**
> 
> And remember:
> 
> 📦 **DATA → SEGMENT → PACKET → FRAME → BITS**
> 
> This is the foundation for understanding how network communication works, how routers and switches operate, and how to analyze network traffic.

---
