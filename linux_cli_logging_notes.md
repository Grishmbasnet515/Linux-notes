
# 📝 Linux Logging - L4EH (2024–2025)

## 📌 Overview

Logging is critical for monitoring, debugging, auditing, and securing a Linux system. This module focuses on:
- Traditional Syslog
- Journald (systemd logging)
- Log management tools (e.g., `logrotate`, `logwatch`)

---

## 📂 Syslog (rsyslog)

**Default log location**: `/var/log/syslog`

### 🔍 View Logs in Real Time
```bash
tail -f /var/log/syslog
```

### 🔎 Filter Logs
```bash
grep -E 'error|warning' /var/log/kern.log
```

### 🔁 Simulate Log Rotation
```bash
logrotate -dv /etc/logrotate.conf
```

### 🧪 Validate Rsyslog Configuration
```bash
rsyslogd -N 1
```

---

## 📦 Logwatch – Summarize Logs

**Install**:
```bash
sudo apt install logwatch
```

**Daily Summary**:
```bash
sudo logwatch --detail low --range today
```

**Email Digest**:
```bash
logwatch --detail High --output mail
```

**Auto-run via Cron**:
```bash
sudo crontab -e
0 0 * * * logwatch --detail Low --range today
```

---

## 📘 Journald (systemd logging)

### 📡 Live Log View
```bash
journalctl -f
```

### 🔍 Filter by Tag and PID
```bash
journalctl -t sshd _PID=1234
```

### 🔍 Advanced Filtering
```bash
sudo journalctl -t kernel --grep='memory' -S today
```

---

## 📤 Remote Logging (Bonus Tips)
- Configure `rsyslog` to send logs to a central server
- Useful in enterprise environments for auditing and incident response

---

## 🧠 Tips for Exams & Labs

- Know where logs are stored: `/var/log/`
- Understand the difference between `syslog` vs `journald`
- Practice using `tail`, `grep`, `logrotate`, `journalctl`, and `logwatch`
