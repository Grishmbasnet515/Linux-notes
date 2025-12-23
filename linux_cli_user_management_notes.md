# 👤 Linux CLI Notes: User Management

---

## 🧾 User & Password Files

- `/etc/passwd`: User account info (`name:password_placeholder:UID:GID:comment:home:shell`)
- `/etc/shadow`: Password-specific info (`name:password:lastchange:min:max:warn:inactive:expire`)

---

## 🔍 Viewing User Info

- Check specific user:  
  ```bash
  grep username /etc/passwd
  getent passwd username
  id username
  ```

---

## 👤 Add / Remove Users

### ➕ Add Users

- Low-level (manual config):  
  ```bash
  sudo useradd -m -s /bin/bash username
  ```
- High-level (interactive):  
  ```bash
  sudo adduser username
  ```

### 🔐 Set Password  
```bash
sudo passwd username
```

### ➖ Remove Users

- Low-level:  
  ```bash
  sudo userdel username
  ```
- High-level (Debian only):  
  ```bash
  sudo deluser --remove-home username
  ```

---

## 👥 Group Management

### View Groups
```bash
getent group groupname
groups username
```

### Add / Remove Groups
```bash
sudo groupadd groupname
sudo groupdel groupname
```

### Add Users to Groups
```bash
sudo usermod -aG group1,group2 username  # Keeps old groups
sudo usermod -G groupname username       # Replaces old groups
sudo gpasswd -a username groupname       # Add
sudo gpasswd -d username groupname       # Remove
```

---

## 🗂️ Shared Directory Example

```bash
sudo mkdir -p /shared/tools
sudo chown :tools_team /shared/tools
sudo chmod 770 /shared/tools
sudo chmod g+s /shared/tools
ls -ld /shared/tools  # verify
```

---

## 🔐 Sudo Privileges

### Edit Sudoers File
```bash
sudo visudo
```

#### Full Access
```
cipher ALL=(ALL:ALL) ALL
```

#### Limited Access
```
ghost ALL=(ALL) NOPASSWD: /usr/bin/nmap, /usr/bin/tcpdump
```

#### Admin Group Access
```
%shadow_admins ALL=(ALL) NOPASSWD: /usr/bin/apt, /bin/journalctl
```

---

## 🔒 Security Policies

### Password Expiry
```bash
sudo chage -M 60 username
```

### Account Expiry
```bash
sudo chage -E $(date -d "+10 days" +%Y-%m-%d) username
```

---

## 🧠 Profiles

### Personal `.profile`
```bash
alias run_tool='/usr/bin/ss -tunlp'
cd /home/username/exploits
```

### Global `/etc/profile.d/custom.sh`
```bash
export PATH=$PATH:/shared/tools
export PS1="[\u@\h \W (\$SHADOW_ROLE)]\$"
if [ -z "$SHADOW_ROLE" ]; then
    export SHADOW_ROLE="Member"
fi
```

---

## 🧹 Auditing & Cleanup

### Review
```bash
cat /etc/passwd
cat /etc/group
groups cipher
groups ghost
sudo grep -E '^sudo|^%sudo' /etc/sudoers /etc/sudoers.d/*
```

### Remove Account
```bash
sudo deluser --remove-home ghost
```

---
