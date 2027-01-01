# 📱 Mobile Networks — How Cell Towers Work

## 🧠 1. What is a Mobile Network?

A **mobile network** allows phones to communicate wirelessly using radio waves and cell towers.

It enables:

- 📞 Voice calls.
- 💬 SMS messages.
- 🌐 Internet access.
- 📡 Mobile data (4G / 5G).

**Basic communication:**

```
📱 MOBILE PHONE
       │
       ▼
   RADIO WAVES
       │
       ▼
  📡 CELL TOWER
       │
       ▼
 MOBILE NETWORK
       │
       ▼
   🌐 INTERNET
```

---

## 📡 2. How Does a Cell Tower Work?

A **cell tower** is a radio access point that connects mobile devices to the operator's network.

Its antennas transmit and receive radio signals.

### Communication process

```
1. PHONE sends a signal
          │
          ▼
2. TOWER receives it
          │
          ▼
3. NETWORK processes it
          │
          ▼
4. NETWORK routes the data
          │
          ▼
5. DESTINATION receives it
```

**Example:** When you open a website:

1. Your phone connects to a nearby cell.
2. The tower receives your request.
3. The mobile network routes the traffic.
4. The website sends data back.
5. Your phone displays the page.

💡 Your phone does not communicate directly with the entire internet through the tower. The operator's core network connects the radio access network to other networks.

![[modern-cellular-architecture-diagram.png]]

---

## 🗺️ 3. What is a Cell?

A **cell** is a geographical area covered by a mobile network's radio equipment.

- Each cell provides wireless coverage.
- Several cells form a larger mobile network.
- Your phone can move between cells.

### Handover (Cell Switching)

When you move, the network can transfer your connection from one cell to another.

```
📱 PHONE
   │
   ▼
📡 CELL A
   │
   │ Movement 🚗
   ▼
📡 CELL B
   │
   ▼
📶 CONNECTION CONTINUES
```

**Handover** = Transferring an active connection between cells.

---

## 📶 4. Mobile Network Generations

|Generation|Technology|Main purpose|
|---|---|---|
|1G|Analogue|Voice calls|
|2G|GSM|Digital calls and SMS|
|3G|UMTS|Mobile internet|
|4G|LTE|High-speed internet|
|5G|5G NR|Faster data and lower latency|

💡 **Remember:**

```
1G → Voice (analogue)
2G → Voice + SMS
3G → Mobile Internet
4G → High-speed Internet
5G → Advanced connectivity
```

---

## 💳 5. What is a SIM Card?

**SIM** = Subscriber Identity Module.

A SIM identifies and authenticates a subscriber to a mobile network.

It contains or provides access to subscription credentials used by the network.

**Main functions:**

- Identifies the mobile subscription.
- Stores authentication information.
- Allows access to the operator's network.

### Types of SIM

#### ① Physical SIM

A removable chip inserted into your phone.

- Can be moved between compatible devices.
- Uses a physical card.
- Common formats: Mini, Micro and Nano SIM.

#### ② eSIM

**Embedded SIM**: A SIM capability built into the device.

- No removable card required.
- Subscription profiles can be downloaded.
- Can support multiple profiles, depending on the device.

#### ③ iSIM

**Integrated SIM**: SIM functionality integrated into a device's system-on-chip (SoC).

- Does not require a separate SIM chip.
- Designed for compact connected devices.
- Useful for IoT technology.

### Quick Comparison

|Type|Description|
|---|---|
|Physical SIM|Removable card|
|eSIM|Embedded SIM hardware|
|iSIM|SIM integrated into the main chip|

---

## 🔐 6. Important Mobile Network Identifiers

These terms are especially important in telecommunications.

### IMSI — International Mobile Subscriber Identity

Identifies a mobile subscription.

- Associated with the subscriber's network identity.
- Used by the network for identification.
- Stored in the SIM environment.

### IMEI — International Mobile Equipment Identity

Identifies the mobile device itself.

- Associated with the phone's hardware.
- Different from the SIM identity.
- Used for equipment identification.

### ICCID — Integrated Circuit Card Identifier

Identifies the SIM card or SIM profile.

- Associated with the SIM.
- Used to identify the card or profile.

### MSISDN — Mobile Station International Subscriber Directory Number

The telephone number associated with a mobile subscription.

- Used to identify the number people call or message.
- Not the same as the IMSI.

### Quick Comparison

|Term|Identifies|
|---|---|
|IMSI|Subscriber identity|
|IMEI|Mobile device|
|ICCID|SIM card/profile|
|MSISDN|Phone number|

> [!tip] 🧠 Easy to Remember
> 
> - **IMSI** = Who is the subscriber?
> - **IMEI** = Which device?
> - **ICCID** = Which SIM?
> - **MSISDN** = Which phone number?

---

## 🏗️ 7. Main Mobile Network Components

|Component|Function|
|---|---|
|UE|User Equipment (your phone)|
|RAN|Radio Access Network|
|BTS|2G base station|
|NodeB|3G base station|
|eNodeB|4G base station|
|gNodeB|5G base station|
|Core Network|Manages connections and services|

### Basic Architecture

```
📱 UE (PHONE)
      │
      ▼
📡 RAN (RADIO ACCESS)
      │
      ▼
🏢 CORE NETWORK
      │
      ▼
🌐 INTERNET / OTHER NETWORKS
```

**Important:** Different mobile generations use different radio access technologies and network architectures.

---

## 🧠 8. Key Takeaways

> [!abstract]
> 
> - 📡 **Cell Tower** = Connects phones to the mobile network.
> - 🗺️ **Cell** = Geographical coverage area.
> - 🔄 **Handover** = Switching between cells.
> - 💳 **SIM** = Identifies and authenticates a subscription.
> - 📲 **eSIM** = Embedded SIM.
> - 🔬 **iSIM** = SIM integrated into the main chip.
> - 🔐 **IMSI** = Subscriber identity.
> - 📱 **IMEI** = Device identity.
> - 💳 **ICCID** = SIM identity.
> - ☎️ **MSISDN** = Telephone number.
> - 🏗️ **Core Network** = Manages mobile network services.

**The big idea:** Your phone communicates with nearby radio equipment, which connects it to the operator's core network and ultimately to other phones and the internet.

---
