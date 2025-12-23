
# ⏰ Linux Task Scheduling Tools – CLI Notes

## 📌 Overview
Automates execution of tasks at specific times or intervals using:
- **Scheduling daemons**
- **Config files**
- **CLI utilities**

🧰 Used for:
- Backups
- Maintenance
- Report generation
- Any recurring automation

---

## 🕒 CRON

### 🔁 What is Cron?
- Background daemon (`crond`)
- Uses `/etc/crontab`, `/etc/cron.d/`, `crontab -e`
- Minute-level precision
- Requires continuous system uptime

### 🧾 Crontab Format
```
# ┌──────── minute (0 - 59)
# │ ┌────── hour (0 - 23)
# │ │ ┌──── day of month (1 - 31)
# │ │ │ ┌── month (1 - 12)
# │ │ │ │ ┌─ day of week (0 - 6) (Sunday=0)
# │ │ │ │ │
# * * * * * command
```

### Examples
- `30 2 * * * /bin/backup_script.sh` → Run every day at 2:30 AM
- `@daily /usr/bin/script.sh`
- `0 0 * * * guy /usr/bin/echo boo >> /tmp/checkfile`

### System vs User Crontab
| System Crontab             | User Crontab               |
|---------------------------|----------------------------|
| `/etc/crontab`, `/etc/cron.d/` | `crontab -e`               |
| Needs username             | No username                |
| Edited by root             | Per-user schedule          |
| Access: `/etc/cron.allow` & `/etc/cron.deny` |            |

### Logging & Debugging
- Output/logs: `/var/log/cron`, `/var/log/syslog`, `journalctl -u cron`
- Redirect output: `>> /path/log 2>&1`

### Best Practices
- Use **absolute paths**
- Set correct **permissions**
- Use **comments** in `crontab -e`
- Implement **error handling** & log checks

---

## 🕓 ANACRON

### ⏩ What is Anacron?
- Runs **missed jobs** on systems not always on
- Interval-based, not time-specific
- Runs daily, weekly, etc.

### 🗂️ Config File: `/etc/anacrontab`
```
# period  delay  job-id    command
1         5      cron.daily  run-parts /etc/cron.daily
```

- **Timestamps stored** in `/var/spool/anacron`
- Triggered at boot and via cron

---

## 📆 AT

### 🧠 Purpose
- One-time scheduled tasks
- Great for future jobs that run only once

### 🛠️ Syntax
```bash
at 14:30
at now + 2 hours
at midnight
at 14:30 Apr 30 2025
```
> End input with **Ctrl+D**

### 📋 Managing AT jobs
| Command       | Purpose                  |
|---------------|--------------------------|
| `atq`         | Show scheduled jobs      |
| `at -c <job>` | View job                 |
| `atrm <job>`  | Remove job               |

---

## 🧩 RUN-PARTS

### ⚙️ What is it?
- Executes all scripts in a directory
- Used by cron/anacron
- Scripts executed **alphabetically**

📁 Example directories:
- `/etc/cron.daily`
- `/etc/cron.weekly`

---

## 🧪 Lab Preparation
Run before starting the advanced lab:
```bash
setuplab_scheduling
```

---

## 🧠 Summary

| Tool      | Purpose                                     |
|-----------|---------------------------------------------|
| `cron`    | Recurring tasks, uptime required            |
| `anacron` | Interval tasks, works even after downtime   |
| `at`      | One-time future jobs                        |
| `run-parts` | Executes directory of scripts (helper tool) |
