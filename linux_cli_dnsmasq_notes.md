
# 🧠 DNSMASQ – Lightweight DNS & DHCP Tool

---

## 📌 What is DNSMASQ?

- Lightweight, open-source tool
- Acts as a **DNS forwarder** and **DHCP server**
- Ideal for:
  - Internal hacker networks
  - Labs
  - VMs
  - Small offices

---

## 🚀 Why Use DNSMASQ?

- Simple setup
- Low resource usage
- DNS caching
- Assign IPs to devices (DHCP)
- Local domain overrides

---

## 🌐 DNS Refresher

- DNS = Domain Name System
- Translates names like `www.example.com` → `93.184.216.34`
- In Linux, `/etc/resolv.conf` defines DNS servers
- Can be overwritten by DHCP or tools

### DNS Flow

| Without DNSMASQ           | With DNSMASQ                         |
|---------------------------|--------------------------------------|
| Client → Public DNS       | Client → DNSMASQ → Cache / Forward   |
| Slower                    | Faster, override possible            |

---

## 🧪 DHCP Refresher

- DHCP assigns IPs to devices automatically
- Guarantees:
  - Unique IPs
  - Configs like Gateway, DNS, Netmask

### DHCP Flow

| Without DNSMASQ | With DNSMASQ                        |
|------------------|-------------------------------------|
| Router handles DHCP | DNSMASQ gives IP, gateway, DNS etc. |

---

## 🔧 Installation

```bash
sudo apt update && sudo apt install dnsmasq
sudo systemctl enable --now dnsmasq
systemctl status dnsmasq
```

---

## ⚙️ Configuration File

- `/etc/dnsmasq.conf`
- Loads extra files from `/etc/dnsmasq.d/`

---

## 🧩 DNS Config in dnsmasq.conf

```ini
# Simple override
address=/double-click.net/127.0.0.1

# Upstream DNS servers
server=/be/1.1.1.1       # Cloudflare for Belgium
server=/nl/8.8.8.8       # Google for Netherlands
server=9.9.9.9           # Default for everything else

# Use local host declarations
# /etc/hosts will be used first
```

---

## 📦 DHCP Configuration

```ini
# Basic IP range
dhcp-range=172.168.0.220,172.168.0.250,24h

# Bind DHCP to a specific NIC
interface=ens32

# Fixed IP for MAC
dhcp-host=00:11:22:33:44:55,192.168.1.10,24h

# Infinite lease
dhcp-host=00:11:22:33:44:55,192.168.1.10,infinite

# Assign hostname
dhcp-host=00:11:22:33:44:55,specificname,192.168.1.10,infinite
```

---

## ⚙️ DHCP Advanced Options

```ini
# DNS server
dhcp-option=option:dns-server,1.1.1.1

# Default gateway
dhcp-option=option:router,192.168.4.4

# Subnet mask
dhcp-option=option:netmask,255.255.255.0

# Domain name
dhcp-option=option:domain-name,example.com

# NTP server
dhcp-option=option:ntp-server,192.168.0.4
```

---

## 🌍 Extra

- TFTP support (for PXE booting)
- Can override public DNS domains
- Ensure DNSMASQ machine has a static IP

---

## 🧪 Lab Reminder

- Set up DNSMASQ on “Original”
- Configure DHCP to hand out IPs
- Use `address=`, `dhcp-range`, `dhcp-host`
- Turn off VMware’s default DHCP service

---

## ✅ Summary

| Feature    | Use                        |
|------------|----------------------------|
| DNS        | Caching, overrides, upstream |
| DHCP       | IP assignment, MAC binding |
| TFTP       | PXE boot                    |
| Config     | `/etc/dnsmasq.conf`         |
