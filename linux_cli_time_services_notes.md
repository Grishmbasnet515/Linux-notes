
# 🕒 Linux Time Services – NTP and Time Management

---

## ⌛ What is Time?

- Time = physics consensus.
- 1 second = 9,192,631,770 vibrations of a Caesium-133 atom.
- System time ≠ Atomic time. Hardware clocks are not precise.

---

## ⏲️ Where Do Systems Get Time?

- Hardware Clock (BIOS) = adjustable
- Internet Atomic Clocks = accurate, external
- Common Sync Protocol: **NTP** (Network Time Protocol)
- NTP fetches time from multiple strata of clocks

---

## 🚀 NTP Overview

- Protocol to synchronize time across networked devices
- Uses **Stratum hierarchy**:
  - **Stratum 0**: Atomic clocks, GPS receivers
  - **Stratum 1**: Directly connected servers (e.g., Google NTP)
  - **Stratum 2+**: Sync with higher strata, used by regular systems

---

## 🏗️ NTP Architecture

- Modes: Client/Server, Peer-to-Peer, Broadcast/Multicast
- Components:
  - Clock Filter
  - Selection Algorithm
  - Cluster Mechanism

---

## 📐 How NTP Works – 4 Timestamps

- **T0**: Client sends request
- **T1**: Server receives request
- **T2**: Server sends reply
- **T3**: Client receives reply

### Calculations:
- **Offset** = ((T1−T0) + (T3−T2)) / 2
- **Delay** = (T3−T0) − (T2−T1)

---

## 🔧 Setting Up NTP on Debian

```bash
sudo apt update
sudo apt install ntp     # installs ntpsec
sudo nano /etc/ntpsec/ntp.conf
sudo systemctl restart ntp
```

- Acts as both client & server by default.

---

## ⚙️ ntp.conf – Key Directives

- `driftfile` – stores clock frequency error (in PPM)
  - Helps speed up sync after reboot.
- `tos` – Time of Service
  - `minclock` – minimum servers to query
  - `minsane` – minimum servers that must be sane
- `restrict` – access control
  - `kod`, `nomodify`, `nopeer`, `noquery`, `limited`
- `server` – specify individual time source
- `pool` – specify a group of servers (load-balanced)
- `iburst` / `burst` – send multiple packets initially/always

---

## 🛡️ Restrict Options – Security

- `kod`: Kiss of death – blocks clients that flood
- `nomodify`: Prevents remote config changes
- `nopeer`: No symmetric peer setups
- `noquery`: Prevents status/info queries
- `limited`: Rate limiting

---

## 🌐 External vs Internal Time Sources

- **External**: `0.pool.ntp.org iburst`
- **Internal**: `server my_own_time_server burst`

---

## ⚠️ NTP Security & Time Attacks

- **Time Shifting Attacks**:
  - Spoofed responses
  - Fake time servers
  - Man-in-the-middle changes clock

- **Why?**:
  - Most NTP isn’t authenticated
  - Clients trust public pools
  - Poor filtering on clients

- **Impact**:
  - Broken logs/audits
  - Auth failures (TLS, Kerberos)
  - Expired certs or invalid sessions
  - Distributed system failure

---

## 🧪 LAB TASKS

1. Set up NTP on “Original” as a time server.
2. Configure “Clone” to sync from “Original”.
3. Adjust time, test sync.
