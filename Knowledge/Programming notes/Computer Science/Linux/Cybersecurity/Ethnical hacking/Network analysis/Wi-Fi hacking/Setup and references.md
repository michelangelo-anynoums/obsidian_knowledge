# 📶 Ethical Wi-Fi Hacking

### 📡 Wi-Fi — Wireless Networking

> [!question] **Wi-Fi** is a wireless networking technology that allows devices to exchange data over radio waves without physical cables. It follows the **IEEE 802.11 standards** and enables devices to connect to a local network and access the internet.

> [!important] *Specifications: * [[Specifications]]

### 🔄 How does it conceptually work?

`Client → Router / Access Point → Internet Provider (ISP) → Server`

> [!important] The **client** (laptop or phone) sends data wirelessly to the router or access point, which forwards it through the **ISP** to the destination server. 
> The response travels back along the same path.

![[client-router-internet-flow.png|604]]

> [!important] **Entire path workflow explained!** [[Workflow]]

> [!abstract] **3D animation:** ![Watch video](https://www.youtube.com/watch?v=Lv8aTcYV_MI)
#### 💻 Cybersecurity tools worth knowing

![[hacking-tools-utilities-image.png|573]]

> [!important] **YouTube refrence:** [Explained!](https://youtu.be/W4-D49TgHK4)

### 🔐 Security & Protocols

> [!important] Wi-Fi security protects data and controls network access through authentication and encryption. During the **4-way handshake** used by WPA/WPA2-Personal, the client and access point derive and confirm session keys using shared credentials, helping establish secure communication.

- **WEP** — Outdated and insecure; easily compromised.
- **WPA** — Introduced improved security but is now obsolete.
- **WPA2** — Uses AES-CCMP for strong encryption; widely supported.
- **WPA3** — Newer and stronger protection, with improved password-based authentication using **SAE**.

> 💡 **Key idea:** Wi-Fi provides the wireless connection, while security protocols protect the data transmitted across it.

> [!question] *Wi-Fi security protocols:* ![Explained!](https://www.youtube.com/watch?v=r_At4vSoVI4)

> [!question] *Every router feature:* [Explained!](https://www.youtube.com/watch?v=rjcMe9GxMmM)

> [!question] *Wi-Fi Generations:* ![Explained!](https://www.youtube.com/watch?v=D_7OuxvKYLQ)

> [!question] *Network devices:* [Explained!](https://www.youtube.com/watch?v=isqT9D2Q2Z0)

> [!question] *Network devices 2:* [Explained!](https://www.youtube.com/watch?v=PY0wzgstIZ4)

> [!question] *Types of routers:* ![Explained!](https://www.youtube.com/watch?v=hoc8iRmKnho)
## 🛠️ Useful Tools

### 📡 Monitoring & Packet Capture

These tools are commonly used to observe Wi-Fi networks, capture wireless traffic, and learn how wireless communication works.

![[header-wifi-adapter-image.png|372]]

### 📚 Related Resources & References

> [!abstract] 🎓 Learning & Theory
> 
> - 📖 **Course Notes:** [[Cybersecurity hands-on course]]
> - 📡 **Wireless Fundamentals:** [[Wireless Fundamentals]]

> [!example] 🛠️ Tools & Utilities
> 
> - ⚡ **Aircrack-ng Suite:** [[Aircrack-ng]]
> - 🔧 **MDK4:** [[mdk4]]

> [!important] 🔍 Practical Analysis
> 
> - 🦈 **Wireshark:** [[Detect deauthentication attacks]] — Detecting and analyzing deauthentication packets.

> [!abstract] OSI model reference: [[OSI model]]

---

### 🔍 Reconnaissance Tools

These tools help discover nearby wireless networks and collect information such as signal strength, channels, encryption type, and connected devices.

> [!question] Reference for reconnaissance tools: [[Analyzing network]]

> [!danger] **Wi-Fi hacking: ** ![Explained!](https://www.youtube.com/watch?v=dZwbb42pdtg)

> [!warning] [Wi-Fi basics](https://youtu.be/vxvAp9drxNg) course explained!

> [!warning] [Wi-Fi basics 2](https://www.youtube.com/watch?v=2Swg_oPNXq8) course explained!


---

### 📶 Popular Alfa Wi-Fi Adapters

These Alfa adapters are popular because they support monitor mode and packet capture on Linux with compatible chipsets.

|Model|Chipset|
|---|---|
|Alfa AWUS036NHA|Atheros AR9271|
|Alfa AWUS036NH|Ralink RT3070|
|Alfa AWUS036ACH|Realtek RTL8812AU|
|Alfa AWUS036ACM|MediaTek MT7612U|
|Alfa AWUS1900|Realtek RTL8814AU|
|Alfa AWUS036AXML|MediaTek MT7921AU (Wi-Fi 6)|
![[wifi-alfa-adapter-image.png|383]]

### ⚙️ System Architecture

> [!important] 🌐 01 · Communication Flow **Overview of network communication**
> 
> → [[Network Card]]

> [!example] 🔌 02 · USB Enumeration & Driver Binding **How USB devices are detected and connected to drivers**
> 
> → [[USB Enumeration]]

> [!info] 🧠 03 · Kernel in Action **Understanding the kernel's role in the system**
> 
> → [[Kernel]]

---

---


## 🤝 The 4-Way Handshake

> [!important] **The 4-Way Handshake:** ![Explained!](https://youtu.be/Yf-Qx8Bm01o)

> [!question] When you connect your phone or laptop to a Wi-Fi network, the device and the router must first make sure they both know the correct Wi-Fi password.

> [!NOTE]
> Instead of sending the password through the air, they use the password to create the same secret keys on both devices.
> 
> Think of it like two people solving the same puzzle. If both get the same answer, they know they both had the correct password, even though they never said the answer out loud.
> 
> The 4-Way Handshake is simply four messages that help both devices agree on new encryption keys.

![[wifi-4-way-handshake-diagram.png|449]]

---

### 🔑 The Master Key (PMK)

> [!important] The **Pairwise Master Key (PMK)** is the main secret key.

> [!NOTE]
> It comes from the Wi-Fi password (or from another login method in business networks).
> 
> You can think of the PMK as a **master key** that is almost never used directly to lock or unlock data.
> 
> Instead, it is used to create other keys.
> 
> 🏠 House example:
> 
> - 🗝️ Master key = stored safely.
>     
> - 🔑 Daily key = used every day to lock and unlock the door.
>     
> 
> This makes the connection more secure because the master key stays protected.

![[wifi-4-way-handshake-diagram-2.png|453]]

---

### 🔒 The Temporal Key (PTK)

> [!important] The **Pairwise Temporal Key (PTK)** is the working key.

> [!NOTE]
> 
> It is created during the 4-Way Handshake using:
> 
> - 🔑 The PMK
>     
> - 🎲 Random numbers made by the router and the device (called _nonces_)
>     
> - 📡 The MAC address of both devices
>     
> 
> Because these values are different every time you connect, a **new PTK is created for every connection**.
> 
> This means that even if you reconnect to the same Wi-Fi with the same password, the encryption key will be different.
> 
> The PTK is then used to encrypt and protect the Wi-Fi traffic.

---

### ⚙️ What Happens During the 4-Way Handshake?

Imagine your laptop wants to join the Wi-Fi.

### 📩 Message 1

The router creates a random number called **ANonce**.

It sends this random number to your laptop.

At this point:

- Router has the PMK ✅
    
- Laptop has the PMK ✅
    
- Both now know ANonce.
    

---

### 📩 Message 2

Your laptop creates its own random number called **SNonce**.

Now the laptop has:

- PMK
    
- ANonce
    
- SNonce
    
- Both MAC addresses
    

Using these values, it calculates the PTK.

It then sends SNonce back to the router.

---

### 📩 Message 3

The router now has everything it needs:

- PMK
    
- ANonce
    
- SNonce
    
- MAC addresses
    

It calculates exactly the same PTK.

If both devices used the correct password, they will create the **same PTK** without sending it over the air.

The router then sends a message telling the laptop that secure communication can begin.

---

### 📩 Message 4

The laptop confirms that everything worked correctly.

Now both sides have the same PTK.

From this point on, Wi-Fi data is encrypted before it is transmitted.

---

### 🧠 Why Use Random Numbers?

The random numbers (ANonce and SNonce) make every connection unique.

Even if:

- 📶 the Wi-Fi name stays the same,
    
- 🔑 the password stays the same,
    

the encryption keys will still be different every time a device connects.

This helps protect against replay attacks and ensures that each session has its own fresh encryption keys.

---

### 📦 Simple Flow

```bash
Password
    │
    ▼
Pairwise Master Key (PMK)
    │
    │ + ANonce
    │ + SNonce
    │ + Router MAC
    │ + Device MAC
    ▼
Pairwise Temporal Key (PTK)
    │
    ▼
Encrypt Wi-Fi traffic
```

---

## 🎯 Summary

- 🔑 The Wi-Fi password is never sent through the air.
    
- 🗝️ The PMK is the master secret.
    
- 🎲 Random numbers make every connection different.
    
- 🔒 The PTK is created during the 4-Way Handshake.
    
- 📡 The PTK encrypts all Wi-Fi traffic after the handshake is complete.
    
- 🤝 The 4-Way Handshake lets both devices prove they know the same password and safely create fresh encryption keys.

---
