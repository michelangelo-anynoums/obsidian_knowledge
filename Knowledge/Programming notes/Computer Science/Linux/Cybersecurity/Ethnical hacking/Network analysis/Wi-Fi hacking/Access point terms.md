# 🌐 Access Point Terms

> [!abstract] 🎯 What is an Access Point? An **Access Point (AP)** connects wireless devices to a network, allowing them to communicate with other network devices.

## 🔑 Essential Terms

### 📡 SSID

**Service Set Identifier** — The wireless network name.

```bash
SSID: Home_WiFi
```

### 🔐 BSSID

**Basic Service Set Identifier** — MAC address identifying a specific AP radio.

```bash
BSSID: AA:BB:CC:11:22:33
```

### 📶 Channel

The radio channel used for wireless communication.

```bash
2.4 GHz → Channels 1–13 (region dependent)
5 GHz   → Multiple channels
6 GHz   → Multiple channels
```

### 🔒 Security

Defines how wireless connections are protected.

```bash
Open   → No authentication
WPA2   → Wireless security
WPA3   → Newer wireless security
```

### 📡 Frequency Band

The radio frequency range used by Wi-Fi.

```bash
2.4 GHz → Longer range
5 GHz   → Higher potential speed
6 GHz   → More available spectrum
```

### 👥 Clients

Devices currently connected to an AP.

```bash
AP: Home_WiFi

Clients:
- Laptop
- Smartphone
- Tablet
```

### 📊 RSSI

**Received Signal Strength Indicator** — Indicates received signal power.

```bash
-30 dBm → Excellent
-50 dBm → Very good
-70 dBm → Weak
-85 dBm → Very weak
```

### 📈 SNR

**Signal-to-Noise Ratio** — Difference between signal strength and background noise.

```
Signal: -50 dBm
Noise:  -90 dBm
SNR:     40 dB → Good
```

### 📡 Noise Floor

Background radio-frequency noise received by a device.

```bash
Noise Floor: -95 dBm
Lower noise → Better signal conditions
```

### 🔄 Beacon Frame

A management frame periodically broadcast by an AP to announce its presence and network capabilities.

```
Beacon:
SSID: Home_WiFi
Channel: 36
Security: WPA2
```

### 🤝 Authentication

The process of verifying a client's identity before allowing network access.

```
Client → Authentication → AP
```

### 🔑 Association

The process through which a wireless client joins an AP.

```
Client → Association Request → AP
AP     → Association Response → Client
```

### 🔁 Roaming

A client moves its connection from one AP to another within a wireless network.

```
AP-01 → AP-02
Client maintains network connectivity
```

### 📶 PHY Rate

**Physical Layer Rate** — The theoretical wireless link rate between devices.

```
PHY Rate: 1200 Mbps
Actual throughput: Usually lower
```

### 🚀 Throughput

The actual amount of data successfully transferred over a connection.

```
Link Rate: 1200 Mbps
Throughput: 750 Mbps
```

### 📦 Latency

The time required for data to travel between two points.

```
Latency: 10 ms → Low
Latency: 100 ms → Higher
```

### 📉 Packet Loss

Percentage of packets that fail to reach their destination.

```
Sent:     1000 packets
Received:  990 packets
Lost:       10 packets

Packet Loss: 1%
```

### ⚠️ Error Correction

Techniques used to detect and correct transmission errors.

```
Data → Encoding → Transmission
                  ↓
             Error detection
                  ↓
             Error correction
```

### 📡 FEC

**Forward Error Correction** — Adds redundant information so a receiver can correct certain errors without retransmission.

```
Original Data + Redundancy
          ↓
       Receiver
          ↓
    Correctable errors
```

### 🔄 Retransmission

Sending data again when the original transmission fails or is not acknowledged.

```
Sender → Packet → Receiver
Sender ← No ACK ← Receiver

Sender → Retransmit
```

### 📩 ACK

**Acknowledgement** — A response confirming successful frame reception.

```
Sender → Data Frame → Receiver
Sender ← ACK Frame  ← Receiver
```

### 🚦 CSMA/CA

**Carrier Sense Multiple Access with Collision Avoidance** — A Wi-Fi method for coordinating access to the shared radio medium.

```
Listen → Wait if busy → Transmit
```

### 📻 MIMO

**Multiple Input Multiple Output** — Uses multiple antennas to improve wireless communication.

```
2x2 MIMO → 2 transmit / receive spatial streams
4x4 MIMO → 4 transmit / receive spatial streams
```

### ⚡ OFDMA

**Orthogonal Frequency Division Multiple Access** — Allows an AP to allocate different frequency resources to multiple clients.

```
AP → Resource Unit 1 → Client A
   → Resource Unit 2 → Client B
   → Resource Unit 3 → Client C
```

### 🔀 VLAN

**Virtual Local Area Network** — Separates network traffic into logical networks.

```
VLAN 10 → Staff
VLAN 20 → Guests
VLAN 30 → IoT
```

### 🧭 DHCP

**Dynamic Host Configuration Protocol** — Automatically assigns IP configuration to clients.

```
Client → DHCP Request
Server → IP: 192.168.1.100
```

### 🌍 Gateway

The device that forwards traffic from a local network to other networks.

```
Client:  192.168.1.100
Gateway: 192.168.1.1
```

### 📋 MAC Filtering

A mechanism that uses MAC addresses to allow or deny network access.

```
Allow: AA:BB:CC:11:22:33
Deny:  DD:EE:FF:44:55:66
```

---

## 🧠 Quick Reference

|Term|Meaning|
|---|---|
|SSID|Wireless network name|
|BSSID|AP radio MAC address|
|RSSI|Received signal strength|
|SNR|Signal-to-noise ratio|
|PHY Rate|Physical link rate|
|Throughput|Actual data transfer rate|
|Latency|Communication delay|
|Packet Loss|Lost data packets|
|Beacon|AP announcement frame|
|ACK|Reception acknowledgement|
|FEC|Forward error correction|
|CSMA/CA|Collision avoidance|
|MIMO|Multiple antennas|
|OFDMA|Shared frequency resources|
|Roaming|Moving between APs|
|VLAN|Logical network separation|
|DHCP|Automatic IP assignment|
|Gateway|Route to other networks|

> [!tip] 💡 Remember
> 
> - **SSID** = Network name
> - **BSSID** = AP identity
> - **RSSI** = Signal strength
> - **SNR** = Signal quality relative to noise
> - **PHY Rate** = Link speed
> - **Throughput** = Actual data speed
> - **ACK** = Confirmation
> - **FEC** = Error correction
> - **Roaming** = Changing AP
> - **VLAN** = Network separation

