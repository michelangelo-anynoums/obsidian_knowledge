# 🌐 Network Card Specifications

![](https://www.youtube.com/watch?v=oo-tn17rUBo)

> [!important] Reference: [[Network card]]

> [!abstract] 🎯 What is it? A **Network Interface Card (NIC)** connects a computer to a network using Ethernet (wired) or Wi-Fi (wireless).

## ⚙️ 1. Main Specifications

| Specification | Description               | Example             |
| ------------- | ------------------------- | ------------------- |
| Interface     | Connection type           | PCIe, USB, M.2      |
| Speed         | Transfer rate             | 1 Gbps              |
| MAC Address   | Hardware identifier       | `A4:5E:60:12:AB:CD` |
| IP Address    | Network identifier        | `192.168.1.100`     |
| Duplex        | Transmission mode         | Full Duplex         |
| MTU           | Maximum packet payload    | 1500 bytes          |
| Standard      | Network technology        | IEEE 802.3          |
| Chipset       | Network controller        | Intel I225-V        |
| Antenna       | Wireless signal equipment | 2x2 MIMO            |
| Frequency     | Wireless band             | 2.4 / 5 / 6 GHz     |

> [!question] *Types of routers:* ![Explained!](https://www.youtube.com/watch?v=hoc8iRmKnho)

> [!question] *Wi-Fi Generations:* ![Explained!](https://www.youtube.com/watch?v=D_7OuxvKYLQ)

> [!question] *Wi-Fi security protocols:* ![Explained!](https://www.youtube.com/watch?v=r_At4vSoVI4)

> [!question] *Every router feature:* ![Explained!](https://www.youtube.com/watch?v=rjcMe9GxMmM)

## 🔌 2. Ethernet Standards (IEEE 802.3)

|Standard|Speed|Description|
|---|---|---|
|802.3i|10 Mbps|Ethernet|
|802.3u|100 Mbps|Fast Ethernet|
|802.3ab|1 Gbps|Gigabit Ethernet|
|802.3bz|2.5 / 5 Gbps|Multi-Gigabit|
|802.3an|10 Gbps|10GBASE-T|
|802.3ae|10 Gbps|10 Gigabit Fiber|

> [!important] 💡 Ethernet standards define wired network communication.

## 📡 3. Wi-Fi Standards (IEEE 802.11)

|IEEE Standard|Wi-Fi Name|Frequency|
|---|---|---|
|802.11a|Wi-Fi 2|5 GHz|
|802.11b|Wi-Fi 1|2.4 GHz|
|802.11g|Wi-Fi 3|2.4 GHz|
|802.11n|Wi-Fi 4|2.4 / 5 GHz|
|802.11ac|Wi-Fi 5|5 GHz|
|802.11ax|Wi-Fi 6 / 6E|2.4 / 5 / 6 GHz|
|802.11be|Wi-Fi 7|2.4 / 5 / 6 GHz|

> [!warning] 💡 Remember:
> - `802.11` = Wireless networking.
> - `802.3` = Wired Ethernet.
> - `802.11x` is not a specific standard.

## 🧩 4. Network Card Chipsets

> [!important] The chipset is the controller responsible for managing network communication.

|Manufacturer|Example Chipset|Technology|
|---|---|---|
|Intel|I219-V|Gigabit Ethernet|
|Intel|I225-V|2.5 GbE|
|Intel|I226-V|2.5 GbE|
|Realtek|RTL8111|Gigabit Ethernet|
|Realtek|RTL8125|2.5 GbE|
|Broadcom|BCM5720|Gigabit Ethernet|
|Qualcomm|QCA9377|Wi-Fi|
|MediaTek|MT7922|Wi-Fi 6E|

> [!warning] 💡 The chipset determines supported capabilities, drivers and compatibility.

## 🏷️ 5. Popular Network Card Brands

|Brand|Products / Technology|
|---|---|
|Intel|Ethernet, Wi-Fi|
|TP-Link|Ethernet, Wi-Fi|
|ASUS|Ethernet, Wi-Fi|
|Realtek|Network controllers|
|Broadcom|Ethernet, Wi-Fi|
|Qualcomm|Wi-Fi controllers|
|D-Link|Network adapters|
|StarTech|PCIe network cards|
|Mellanox / NVIDIA|High-speed Ethernet|

> [!danger] 💡 A card's brand and chipset manufacturer are not necessarily the same.

## 🚀 6. Advanced Wi-Fi Features

|Feature|Description|
|---|---|
|MIMO|Multiple antennas transmit/receive data|
|MU-MIMO|Communicates with multiple clients simultaneously|
|OFDMA|Divides channels into smaller resource units|
|Beamforming|Directs signal towards devices|
|TWT|Schedules device wake-up times|
|BSS Coloring|Helps distinguish overlapping Wi-Fi networks|
|WPA2|Wireless security protocol|
|WPA3|Newer wireless security protocol|
|WMM|Wireless traffic prioritization|
## Wi-Fi Standards and Modulation Speeds

|Wi-Fi Standard|IEEE Version|Modulation|Maximum Theoretical Speed|
|---|---|---|---|
|Wi-Fi 1|802.11b|DSSS / CCK|11 Mbps|
|Wi-Fi 2|802.11a|OFDM|54 Mbps|
|Wi-Fi 3|802.11g|OFDM|54 Mbps|
|Wi-Fi 4|802.11n|OFDM / MIMO|600 Mbps|
|Wi-Fi 5|802.11ac|OFDM / 256-QAM|6.9 Gbps|
|Wi-Fi 6|802.11ax|OFDMA / 1024-QAM|9.6 Gbps|
|Wi-Fi 6E|802.11ax|OFDMA / 1024-QAM|9.6 Gbps|
|Wi-Fi 7|802.11be|OFDMA / 4096-QAM|46 Gbps|

## Modulation Comparison

|Modulation|Bits per Symbol|
|---|---|
|BPSK|1|
|QPSK|2|
|16-QAM|4|
|64-QAM|6|
|256-QAM|8|
|1024-QAM|10|
|4096-QAM|12|

### Important Notes

- **QAM:** Higher modulation means more bits transmitted per symbol.
- **OFDMA:** Divides the channel into smaller resource units to serve multiple devices efficiently.
- **MIMO:** Uses multiple antennas to increase throughput.
- **Theoretical speed:** Actual speeds are usually lower and depend on channel width, signal quality, interference and spatial streams.

### 📶 MIMO Configurations

```
1x1 → 1 transmit / 1 receive stream
2x2 → 2 transmit / 2 receive streams
3x3 → 3 transmit / 3 receive streams
4x4 → 4 transmit / 4 receive streams
```

> [!important] 💡 More spatial streams can increase throughput, provided the router and client support them.

### ⚡ OFDMA vs MU-MIMO

```
MU-MIMO → Multiple devices communicate simultaneously.

OFDMA   → One channel is divided into smaller
          resource units for multiple devices.
```

## 📻 7. Wireless Frequency & Channels

|Band|Characteristics|
|---|---|
|2.4 GHz|Longer range, more interference|
|5 GHz|Higher speeds, shorter range|
|6 GHz|More available spectrum, less congestion|

**Channel width:**

```
20 MHz  → Narrow channel
40 MHz  → Wider channel
80 MHz  → High throughput
160 MHz → Very high throughput
320 MHz → Wi-Fi 7
```

## 🔗 8. Physical Interfaces

|Interface|Description|
|---|---|
|PCIe x1|Internal expansion card|
|PCIe x4|Higher-bandwidth expansion|
|USB 3.0|External network adapter|
|M.2 Key E|Internal Wi-Fi adapter|
|RJ45|Ethernet connector|
|SFP|Fiber/copper transceiver interface|
|SFP+|Common 10 Gbps interface|
|QSFP28|Common 100 Gbps interface|

## 📦 9. MTU & Jumbo Frames

```
Standard Ethernet MTU → 1500 bytes
Jumbo Frames          → Typically 9000 bytes
```

> [!danger] 💡 Larger frames can reduce protocol overhead but require compatible network equipment.

## ↔️ 10. Duplex & Link Speed

```
Half Duplex → Send OR receive.
Full Duplex → Send AND receive simultaneously.
Auto-Negotiation → Devices agree on link capabilities.
```

**Example:**

```
Speed:       2500 Mbps
Duplex:      Full
Auto-Neg:    On
Link Status: Up
```

## 💻 11. Check Network Card Specifications

### Linux

```bash
# List network interfaces
ip link

# Display IP configuration
ip addr

# Identify network controllers
lspci | grep -i ethernet
lspci | grep -i network

# Show Ethernet capabilities
sudo ethtool eth0

# Show driver and chipset information
sudo ethtool -i eth0

# Display Wi-Fi capabilities
iw list

# Show wireless connection
iw dev

# Show loaded wireless drivers
lsmod | grep -E 'ath|iwl|mt76|rtw|brcm'
```
### Windows PowerShell

```powershell
# List network adapters
Get-NetAdapter

# Display complete adapter information
Get-NetAdapter | Format-List *

# Show IP configuration
ipconfig /all

# Display adapter drivers
Get-CimInstance Win32_NetworkAdapter

# Show advanced adapter properties
Get-NetAdapterAdvancedProperty
```

## 🧠 12. Quick Summary

```
NIC          → Network interface card
IEEE 802.3   → Ethernet standards
IEEE 802.11  → Wi-Fi standards
Chipset      → Network controller
MAC          → Hardware address
IP           → Network address
MIMO         → Multiple spatial streams
MU-MIMO      → Multiple-user communication
OFDMA        → Channel resource allocation
Beamforming  → Directional wireless signal
MTU          → Maximum packet payload
RJ45         → Ethernet connector
PCIe         → Internal expansion interface
SFP+         → 10 Gbps transceiver interface
WPA3         → Wireless security
```

> [!tip] ⭐ Key concept When evaluating a network card, look at its **IEEE standard, chipset, maximum speed, interface, frequency bands, spatial streams and supported features**.

