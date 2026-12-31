# 🔥 UFW — Uncomplicated Firewall

> [!info] What is UFW? **UFW (Uncomplicated Firewall)** is a user-friendly frontend for managing Linux firewall rules. It simplifies firewall configuration using either `iptables` or `nftables` as the underlying backend.

---

## ⚙️ 1. Installation

Install UFW using APT:

```bash
sudo apt install ufw
```

---

## 🚀 2. Basic Commands

Manage the firewall with the following commands:

```bash
# Enable firewall
sudo ufw enable

# Disable firewall
sudo ufw disable

# Check firewall status
sudo ufw status

# Display detailed status
sudo ufw status verbose

# Reload firewall rules
sudo ufw reload
```

---

## 🛡️ 3. Default Policies

Default policies define how the firewall handles incoming and outgoing traffic.

```bash
# Block all incoming connections
sudo ufw default deny incoming

# Allow all outgoing connections
sudo ufw default allow outgoing
```

|Policy|Description|
|---|---|
|`deny incoming`|🚫 Block incoming connections by default.|
|`allow outgoing`|✅ Allow outgoing connections by default.|

> [!tip] Best Practice A common server configuration is to deny incoming traffic by default while allowing outgoing connections.

---

## 🔓 4. Allow Connections

Allow incoming traffic through specific ports:

```bash
# Allow SSH
sudo ufw allow 22

# Allow HTTP
sudo ufw allow 80

# Allow HTTPS
sudo ufw allow 443

# Allow TCP port 8080
sudo ufw allow 8080/tcp

# Allow UDP port 53
sudo ufw allow 53/udp
```

### Allow Applications by Name

UFW supports predefined application profiles.

```bash
# List available application profiles
sudo ufw app list

# Allow SSH application
sudo ufw allow OpenSSH
```

> [!info] Application Profiles Application profiles define the ports and protocols required by specific applications, making firewall configuration easier.

---

## 🔒 5. Block Connections

Explicitly deny traffic through specific ports:

```bash
# Block Telnet
sudo ufw deny 23

# Block TCP port 8080
sudo ufw deny 8080/tcp
```

---

## 🎯 6. Allow Specific IP Addresses

You can restrict access by allowing individual IP addresses or entire subnets.

### Allow a Specific IP

```bash
sudo ufw allow from 192.168.1.100
```

### Allow an IP to Access a Specific Port

```bash
sudo ufw allow from 192.168.1.100 to any port 22
```

### Allow an Entire Subnet

```bash
sudo ufw allow from 192.168.1.0/24
```

> [!tip] Access Control Restricting access to trusted IP addresses is useful for services such as SSH and internal administration interfaces.

---

## 🗑️ 7. Delete Firewall Rules

There are two ways to remove existing firewall rules.

### Method 1: Delete by Rule Definition

Specify the original rule:

```bash
# Delete HTTP allow rule
sudo ufw delete allow 80

# Delete Telnet deny rule
sudo ufw delete deny 23
```

### Method 2: Delete by Rule Number

First, display numbered firewall rules:

```bash
sudo ufw status numbered
```

Then delete the desired rule:

```bash
sudo ufw delete 2
```

> [!warning] Important Rule numbers can change after deleting entries. Always check `sudo ufw status numbered` before removing another rule.

---

## 📋 8. View Firewall Rules

Use these commands to inspect the current firewall configuration:

```bash
# Display firewall status and rules
sudo ufw status

# Display numbered rules
sudo ufw status numbered

# Display rules added through UFW
sudo ufw show added
```

---

## ⚡ 9. Practical Example — Linux Server Configuration

The following example demonstrates a basic firewall configuration for a Linux web server.

### Step 1: Configure Default Policies

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

### Step 2: Allow SSH Access

```bash
sudo ufw allow 22/tcp
```

### Step 3: Allow Web Traffic

```bash
# HTTP
sudo ufw allow 80/tcp

# HTTPS
sudo ufw allow 443/tcp
```

### Step 4: Enable the Firewall

```bash
sudo ufw enable
```

### Step 5: Verify the Configuration

```bash
sudo ufw status verbose
```

> [!warning] ⚠️ Important — SSH Access If you are connected to your Linux server remotely through SSH, **allow your SSH port before enabling UFW**.
> 
> Otherwise, enabling the firewall could block your current SSH connection and prevent future remote access.

---

## 🧠 10. Quick Reference

|Command|Description|
|---|---|
|`sudo ufw enable`|Enable firewall|
|`sudo ufw disable`|Disable firewall|
|`sudo ufw status`|Display firewall status|
|`sudo ufw status verbose`|Display detailed status|
|`sudo ufw allow PORT`|Allow incoming traffic on a port|
|`sudo ufw deny PORT`|Block incoming traffic on a port|
|`sudo ufw delete RULE`|Delete a firewall rule|
|`sudo ufw reload`|Reload firewall rules|
|`sudo ufw reset`|Reset UFW configuration|
|`sudo ufw status numbered`|Display numbered rules|
|`sudo ufw app list`|List available application profiles|

---
