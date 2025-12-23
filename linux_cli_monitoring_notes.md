
# 🖥️ Linux Monitoring - L4EH (2024–2025)

## 📌 Goals
Learn to monitor:
- System performance
- User activity
- Network activity
- Services and daemons

---

## 🧠 Key Concepts

### 🧍 User Activity

```bash
who          # who is logged in
w            # who is doing what
last         # login history
lastlog      # last login of all users
```

### 💾 System Load & Usage

```bash
top          # dynamic view of processes
htop         # improved version of top
uptime       # how long system has been running
vmstat       # memory, processes, I/O stats
free -h      # memory usage
```

---

## 📦 Services and Daemons

```bash
systemctl status <service>
ps aux | grep <service>
journalctl -u <service>
```

---

## 🌐 Network Monitoring

```bash
ip a                      # IP addresses
ss -tuln                  # open ports
netstat -anp              # all network connections
lsof -i                   # list open files related to network
tcpdump -i eth0 port 80   # capture HTTP traffic
```

---

## 📊 File System & Disk Usage

```bash
df -h       # disk free space
du -sh *    # disk usage in current directory
lsblk       # block device info
mount       # mounted file systems
```

---

## 🔍 Process Monitoring

```bash
ps aux                  # all processes
pstree                 # process tree
top / htop             # resource-intensive processes
kill -9 <PID>          # force kill a process
```

---

## 🎯 Bonus Tools

- `iotop`: Monitor disk I/O by process
- `iftop`: Real-time bandwidth monitoring
- `glances`: All-in-one system monitor
- `strace`: Trace system calls

---

## 📁 Logs

```bash
journalctl
tail -f /var/log/syslog
```

---

## 🧠 Exam Tips

- Use `top`, `htop`, and `free` for live performance views
- Use `journalctl` and `systemctl` for services
- Know how to inspect user and network activity
