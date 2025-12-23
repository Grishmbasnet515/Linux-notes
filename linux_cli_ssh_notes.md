
# 🔐 Linux CLI Notes: SSH (Safe Remote Access) — L4EH 2024–2025

## 🧠 Why SSH?
- Secure alternative to Telnet.
- Used to manage remote servers safely.
- Default port: `22`
- Encrypts (almost) all traffic between client and server.

---

## 🕰️ Legacy System: Telnet
- Telnet uses **port 23**, sends data **in plaintext** (e.g. usernames/passwords).
- No encryption → security risk.
- Still used occasionally on legacy systems for probing services.

---

## 🚀 SSH Essentials

### 🔌 SSH Functionality
- SSH = Secure Shell
- Supports remote access, file transfer, tunneling, proxying.
- Server must have **ssh server** running (e.g., `OpenSSH`, `Dropbear`).
- Client tools: Included in most Linux distros and Windows.

### 🧑‍💻 Connect to a Remote Host
```bash
ssh username@hostname_or_ip
```

### 📁 Copy Files Using `scp`
```bash
scp user@host:/path/to/sourcefile /local/destination
scp /local/sourcefile user@host:/path/to/destination
scp user@host:/srcfile user@otherhost:/destfile
```

### 📁 Use `sftp` for Interactive Transfer
```bash
lcd              # Change local directory
cd               # Change remote directory
lls              # List local files
ls               # List remote files
get <file>       # Download file from remote to local
put <file>       # Upload file to remote
get -r <dir>     # Download entire directory
put -r <dir>     # Upload entire directory (dir must exist!)
```

---

## 🌐 Port Forwarding / Tunneling

### 🔄 Local Port Forwarding
Redirect local port to remote service:
```bash
ssh user@remote -L 9999:localhost:80
```

### 🌍 Remote Port Forwarding
Expose a local service to a remote network:
```bash
ssh user@remote -R 9999:localhost:22
```

### 🧦 Full SOCKS Proxy Tunnel
Tunnel all traffic through a SOCKS proxy:
```bash
ssh -D 1080 user@remote
```

### 🔁 Proxy Hopping (Chain Proxies)
Connect through multiple intermediate machines:
```bash
ssh -D 1080 -J user@host1,user@host2 user@finalhost
```

---

## ⚙️ SSH Configuration

### Server Configuration File: `/etc/ssh/sshd_config`
- `#Port 22` – default listening port
- `#PermitRootLogin prohibit-password` – disable root login by password
- Most settings are commented with their **current values**

---

## 🔑 SSH Keys (Authentication Method)

### 🔐 SSH Key Basics
- Uses **public/private key pairs**
- **Private key**: Must be guarded (never shared)
- **Public key**: Shared with servers

### 🗝️ Generate Key Pair
```bash
ssh-keygen
```

### 🧰 Permissions (Client Side)
```bash
~/.ssh              # Directory (chmod 700)
~/.ssh/id_rsa       # Private key (chmod 600)
```

### 📥 Setting Up Keys on Server
```bash
# Remote .ssh directory
/home/user/.ssh                     # (chmod 700)
~/.ssh/authorized_keys              # (chmod 600)

# Add key manually:
cat public_key_file >> ~/.ssh/authorized_keys
```

### 🚀 Automated Setup (Linux only)
```bash
ssh-copy-id username@remote_host
```

---

## 📝 Summary Table

| Feature           | Tool / Option                         |
|------------------|----------------------------------------|
| Remote Login     | `ssh user@host`                        |
| File Copy        | `scp`, `sftp`                          |
| Tunneling        | `-L`, `-R`, `-D`, `-J` flags            |
| Config File      | `/etc/ssh/sshd_config`                 |
| Keys Setup       | `ssh-keygen`, `ssh-copy-id` (Linux)    |
| Port             | Default is `22`                        |

---

