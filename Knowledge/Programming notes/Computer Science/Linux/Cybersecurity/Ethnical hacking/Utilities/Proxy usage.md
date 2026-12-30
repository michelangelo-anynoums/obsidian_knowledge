# 🕵️ ProxyChains — Kali Linux

## 🧠 1. What is ProxyChains?

> [!warning] **ProxyChains** is a Linux tool that redirects supported application connections through one or more proxy servers.

Instead of connecting directly, traffic passes through a proxy.


```
YOUR MACHINE
     │
     ▼
  PROXY 1
     │
     ▼
  PROXY 2
     │
     ▼
 DESTINATION
```

**Main purpose:** Route application traffic through configured proxies.

---

## ⚙️ 2. Installation

Install ProxyChains on Kali Linux:

```bash
sudo apt update
sudo apt install proxychains4
```

Check installation:

```bash
proxychains4 --help
```

---

## 📝 3. Configuration

Open the configuration file:

```bash
sudo nano /etc/proxychains4.conf
```

Important settings:

|Setting|Purpose|
|---|---|
|`dynamic_chain`|Skips unavailable proxies|
|`strict_chain`|Requires proxies in order|
|`random_chain`|Selects proxies randomly|
|`proxy_dns`|Routes DNS resolution through the proxy mechanism|

Only one chain mode should be enabled at a time.

### Proxy List

At the bottom, find:

```ini
[ProxyList]
```

General format:

```
TYPE  IP_ADDRESS  PORT
```

Example using a locally configured SOCKS5 proxy:

```ini
socks5 127.0.0.1 9050
```

Save in Nano:

```
CTRL + O → ENTER → CTRL + X
```

---

## 💻 4. Basic Usage

The general syntax is:

```bash
proxychains4 PROGRAM
```

Example:

```bash
proxychains4 curl https://example.com
```

This launches `curl` through the configured proxy route.

**Remember:**

```
NORMAL:
curl https://example.com

WITH PROXYCHAINS:
proxychains4 curl https://example.com
```

---

## 🔍 5. Important Commands

|Command|Purpose|
|---|---|
|`proxychains4 --help`|Show help|
|`man proxychains4`|Read manual|
|`sudo nano /etc/proxychains4.conf`|Edit configuration|
|`proxychains4 curl URL`|Run curl through proxy|
|`proxychains4 -q COMMAND`|Run without proxy log messages|

---

## ⚠️ 6. Important Things to Remember

> [!warning] Limitations
> 
> - ProxyChains mainly supports TCP connections.
> - UDP and ICMP traffic are not supported.
> - Not every application works with ProxyChains.
> - DNS configuration matters.
> - A proxy does NOT guarantee anonymity.
> - Never assume traffic is protected without verifying the actual route.

---

> [!abstract] 🧠 Key Takeaways
> 
> - **ProxyChains** = Redirects supported connections through proxies.
> - **Proxy** = Intermediate server.
> - **Dynamic Chain** = Skips unavailable proxies.
> - **Strict Chain** = Requires the configured chain.
> - **Random Chain** = Selects proxies randomly.
> - **proxychains4 COMMAND** = Runs a program through ProxyChains.
> 
> **The big idea:** ProxyChains acts as an intermediary between an application and its network destination.

---

## 🎬 7. Reference

- ![▶️ How to Configure ProxyChains on Kali Linux – NetworkChuck](https://www.youtube.com/watch?v=qsA8zREbt6g)

---
