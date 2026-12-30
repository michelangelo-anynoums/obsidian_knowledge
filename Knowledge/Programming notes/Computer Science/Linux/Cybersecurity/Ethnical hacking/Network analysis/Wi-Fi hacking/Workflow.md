![[ethernet-fiber-optics-image.png|510]]

# 🌐 From Client to Server — How the Internet Really Works

> [!abstract] 🎯 Goal Understand what happens to your data when you connect to the internet, what your ISP can see, where information can leak, and how to securely erase your router before selling it.

---

## 1. 🖥️ Client → Router

Your client is any device connected to the network.

```
Laptop / Phone
      |
      | Wi-Fi / Ethernet
      v
    Router
```

Your device creates a network packet.

Example:

```
Source IP:      192.168.1.20
Destination IP: 93.184.216.34
Protocol:       TCP
Destination:    Port 443 (HTTPS)
```

The router typically performs:

- **DHCP** — assigns your device a local IP.
- **DNS forwarding** — forwards domain lookups.
- **NAT** — translates private IP addresses into your public IP.
- **Firewall** — filters incoming and outgoing traffic.
- **Wi-Fi encryption** — protects wireless communication.

Example local network:

```
Router:  192.168.1.1
Laptop:  192.168.1.20
Phone:   192.168.1.21
TV:      192.168.1.22
```

Your local IP is not normally visible to websites.

---

## 2. 🔀 Router → ISP

Your router sends traffic through the modem or ONT (fiber connection).

```
Client
  |
Router (NAT)
  |
Modem / ONT
  |
ISP Network
```

Your ISP assigns or provides access to a public IP address.

Example:

```
Private IP: 192.168.1.20
Public IP:  85.xxx.xxx.xxx
```

NAT translates the outgoing connection:

```
192.168.1.20:51500
        |
        v
85.xxx.xxx.xxx:62001
```

The ISP transports your traffic across its network.

---

## 3. 👁️ What EXACTLY Can Your ISP See?

Your ISP can observe network metadata and, depending on encryption and configuration, some content.

|Information|ISP visibility|
|---|---|
|Public IP address|✅ Yes|
|Connection timestamps|✅ Yes|
|Data volume|✅ Yes|
|Destination IP|✅ Yes|
|DNS queries|⚠️ Depends|
|Domain names|⚠️ Often inferable|
|Full HTTPS URL|❌ Normally no|
|HTTPS page content|❌ Normally no|
|Passwords over HTTPS|❌ Normally no|
|HTTP page content|⚠️ Yes|
|Your local files|❌ No|

### Example: HTTPS

You visit:

```
https://example.com/account/profile
```

Your ISP can generally see:

```
Destination IP: 93.184.216.34
Domain:         example.com (often)
Protocol:       HTTPS
Traffic size:   15 KB
Timestamp:      12:30:15
```

But normally cannot see:

```
/account/profile
Username
Password
Page contents
Messages
```

> [!warning] **Important:** HTTPS encrypts application content, not all connection metadata.

### DNS is particularly interesting

Without encrypted DNS:

```
Laptop
  |
  | DNS: example.com
  v
ISP DNS Resolver
  |
  v
93.184.216.34
```

Your ISP's DNS resolver can see the domain you request.

With encrypted DNS (DoH / DoT):

```
Laptop
  |
  | Encrypted DNS
  v
DNS Provider
```

> [!danger] The ISP cannot directly read the DNS request, although it may still infer domains from other metadata.

---

## 4. 🌍 ISP → Internet → Server

Your traffic travels through multiple networks.

```
CLIENT
  |
ROUTER
  |
ISP
  |
TRANSIT / PEERING
  |
DESTINATION NETWORK
  |
WEB SERVER
```

> [!important] Internet routing uses BGP (Border Gateway Protocol).
BGP exchanges information about which networks can reach other networks.

Example:

```
Your IP
  |
ISP AS64500
  |
Transit AS64501
  |
Server AS64502
  |
93.184.216.34
```

> [!important] An AS (Autonomous System) is a network operated under a common routing policy.
The destination server receives a connection from your public IP, or from an intermediate VPN/proxy address if you use one.

---

## 5. 🖥️ What Does the Server Receive?

Example HTTPS request:

```
GET /products?id=123 HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
Cookie: session=abc123
```

The server can receive:

- Your apparent public IP address.
- Requested URL and query parameters.
- HTTP headers.
- Browser and device information.
- Cookies and session identifiers.
- Account information you submit.
- Request timestamps.

HTTPS encrypts this request in transit, but the destination server decrypts it.

> [!warning] **Remember:** Encryption protects data between endpoints. It does not hide data from the endpoint itself.

---

## 6. 🚨 Where Can Information Leak?

|Location|Possible exposure|
|---|---|
|🖥️ Client|Malware, browser history, saved passwords|
|📡 Wi-Fi|Weak password, rogue access point|
|🔀 Router|DNS logs, admin credentials, firmware vulnerabilities|
|🌐 ISP|IP addresses, metadata, DNS if unencrypted|
|🔎 DNS provider|Requested domain names|
|🔐 VPN provider|Traffic metadata and destination information|
|🖥️ Server|IP, cookies, account and request data|
|📊 Third parties|Tracking scripts, analytics, advertising|

### Common DNS leak example

```
VPN: ON
DNS: ISP resolver
```

Your traffic uses the VPN, but DNS requests still go to your ISP.

This is a DNS leak.

### IPv6 leak example

```
IPv4 → VPN
IPv6 → ISP
```

Your IPv6 traffic may bypass a VPN that does not properly support IPv6.

### WebRTC leak

Some browser configurations can expose network addresses through WebRTC connections.

### Browser fingerprinting

Websites can combine:

```
Browser version
+ Operating system
+ Screen resolution
+ Installed features
+ Language
= Browser fingerprint
```

This can help identify returning users even without traditional cookies.

---

## 7. 🔐 What Actually Protects Your Privacy?

|Technology|What it protects|
|---|---|
|HTTPS / TLS|Content between client and server|
|WPA2 / WPA3|Wireless network traffic|
|DoH / DoT|DNS requests in transit|
|VPN|Hides destination traffic from your ISP; VPN provider becomes a new trust point|
|Tor|Routes traffic through multiple relays|
|Firewall|Controls network connections|

### Example: Normal vs VPN

**Without VPN:**

```
You → ISP → Website
```

ISP sees destination IP and potentially domain metadata.

**With VPN:**

```
You → ISP → VPN → Website
```

> [!important] ISP sees the VPN connection, not normally the final destination.
The VPN provider can see your connecting IP and may observe destination metadata.

> [!warning] A VPN does not make you anonymous.

---

## 8. 🧹 Selling Your Router or Moving Home

A router can retain more information than you expect.

Potentially stored information:

```
Wi-Fi SSID
Wi-Fi password
Admin password
ISP credentials
WAN configuration
DNS settings
DHCP leases
Connected device history
Port forwarding rules
VPN configuration
Firewall rules
System logs
Cloud account association
```

> [!warning] Not every router stores all these items, and some logs disappear after reboot or over time.

### Before selling your router

**1. Save what you need**

Export configuration only if necessary. Remember that configuration backups can contain passwords and other secrets.

**2. Remove external associations**

- Unlink the router from its manufacturer's cloud account.
- Disable remote administration.
- Remove any associated management subscriptions.
- Remove ISP-specific credentials where applicable.

**3. Perform a factory reset**

Use the router's physical reset button or its official administration interface.

The reset should restore factory configuration.

**4. Verify the reset**

After reboot:

```
SSID: Factory default
Admin: Factory setup
Configuration: Default
Custom VPN: Removed
Custom DNS: Removed
```

Follow the manufacturer's reset procedure. A factory reset is not necessarily a forensic secure erase of every storage chip.

**5. Remove external storage**

If the router has USB storage, an SD card or removable media, erase and remove it separately.

**6. Remove the router from your ISP account**

If the ISP supplied the equipment, check whether it must be returned instead of sold.

### When moving to a new home

Your old router may contain:

```
Old ISP credentials
Old WAN configuration
Old DNS settings
Old Wi-Fi password
Old port forwarding
Old static IP configuration
```

Before connecting it to a new ISP:

- Factory-reset it.
- Configure the new WAN connection.
- Set a new Wi-Fi name and password.
- Change the administrator password.
- Update firmware.
- Disable unnecessary remote management.

---

## 9. 🧠 The Complete Journey

```
[ CLIENT ]
    |
    | Creates IP packet
    v
[ ROUTER ]
    |
    | NAT + Firewall
    v
[ MODEM / ONT ]
    |
    v
[ ISP ]
    |
    | Routing + DNS (if ISP resolver)
    v
[ INTERNET ]
    |
    | BGP / Transit / Peering
    v
[ DESTINATION NETWORK ]
    |
    v
[ SERVER ]
    |
    | TLS termination
    | HTTP processing
    v
[ APPLICATION ]
```

### Final mental model

- 🖥️ **Client:** Creates and sends the request.
- 🔀 **Router:** Connects local devices to external networks.
- 🌐 **ISP:** Provides connectivity and can observe network metadata.
- 🔎 **DNS:** Translates domain names into IP addresses.
- 🔐 **TLS:** Encrypts application data in transit.
- 🖥️ **Server:** Receives and processes the decrypted request.

> [!important] The most important concept Privacy is not a single switch. It is a chain of trust. Every device, network, DNS provider, VPN provider and server can have access to different parts of your information.