
# 🌐 Linux CLI Notes: Networking Tools & Interfaces

---

## 🔌 Interface Management

### `ip` command
- Modern replacement for `ifconfig`
- Show interfaces:
```bash
ip a
```
- Bring interface up/down:
```bash
sudo ip link set enp0s3 up
sudo ip link set enp0s3 down
```
- Assign IP:
```bash
sudo ip addr add 192.168.1.10/24 dev enp0s3
```
- Delete IP:
```bash
sudo ip addr del 192.168.1.10/24 dev enp0s3
```
- Check route table:
```bash
ip r
```

---

## 📶 Connectivity Check

### `ping`, `traceroute`, `nslookup`, `dig`
- `ping <host>`: basic connectivity
- `traceroute <host>`: hop analysis
- `nslookup`, `dig`: DNS lookup tools

---

## 🧠 Traditional Networking (`/etc/network/interfaces`)
- Static IP example:
```
auto enp0s3
iface enp0s3 inet static
  address 192.168.1.100
  netmask 255.255.255.0
  gateway 192.168.1.1
```
- Use:
```bash
sudo ifdown enp0s3
sudo ifup enp0s3
```

---

## 📡 NetworkManager Tools

### `nmcli` (CLI)
- List connections:
```bash
nmcli con show
```
- Bring up/down:
```bash
nmcli con up enp0s3
nmcli con down enp0s3
```
- Add static IP:
```bash
nmcli con mod enp0s3 ipv4.addresses "192.168.1.99/24"
nmcli con mod enp0s3 ipv4.gateway "192.168.1.1"
nmcli con mod enp0s3 ipv4.method manual
nmcli con up enp0s3
```
- Revert to DHCP:
```bash
nmcli con mod enp0s3 ipv4.method auto
```

### `nmtui` (GUI tool in terminal)
- Type:
```bash
nmtui
```
- Navigate to:
  - "Edit a connection" → Set static IP
  - "Activate a connection" → Enable/disable

---

## 🛠️ Misc Commands
- Show hostname:
```bash
hostname
hostnamectl
```
- Set hostname:
```bash
sudo hostnamectl set-hostname mymachine
```

---

## 🧪 Lab Tip
Before starting labs:
```bash
setuplab_network
```

---

## 🧠 Summary

| Tool     | Purpose                             |
|----------|-------------------------------------|
| `ip`     | Interface control (modern)          |
| `ifup/down` | Traditional static config        |
| `nmcli`  | NetworkManager CLI tool             |
| `nmtui`  | Text GUI for networking             |
| `ping`   | ICMP echo test                      |
| `dig` / `nslookup` | DNS info lookup           |
