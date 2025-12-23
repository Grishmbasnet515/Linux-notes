
# 🧩 systemd CLI Notes – Linux Boot and Service Manager

## 🔥 What is systemd?
- Replacement for old `init` system (SysV)
- Manages system startup, services, resources
- Runs as PID 1 – “The Prime Process”
- Used by most modern Linux distributions

## 🛠️ Linux Boot Process (with systemd)
1. `systemd` loads its configuration
2. Determines boot goal (usually `default.target`)
3. Resolves all unit dependencies
4. Activates dependencies + target
5. Reacts to system events post-boot

---

## 📂 systemd Units
- **Unit = configuration file that defines a service or action**
- Format: `name.type` (e.g., `ssh.service`)
- Common types:
  - `service` – Service processes (e.g., ssh)
  - `socket` – Activated on network activity
  - `device` – Represents hardware devices
  - `mount`, `automount` – File systems
  - `path` – Watches a file/dir to trigger actions
  - `target` – Logical group of units (like runlevel)
  - `snapshot` – Saves system state

---

## 🧾 Unit File Locations (in order of precedence)
1. `/etc/systemd/system` – Custom config
2. `/run/systemd/system` – Runtime config
3. `/lib/systemd/system` – Package config

---

## ⚙️ Unit File Structure
```ini
[Unit]
Description=...
After=network.target
Requires=...

[Service]
ExecStart=/usr/bin/your-service
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

## 🔗 Dependencies
- `Requires=` → hard dependency (fail if missing)
- `Wants=` → soft dependency (doesn’t fail if missing)
- `Before=`, `After=` → order of execution
- `WantedBy=` → used in reverse (via `systemctl enable`)

---

## 🔧 Common systemctl Commands

| Command | Description |
|--------|-------------|
| `systemctl start x` | Starts service immediately |
| `systemctl stop x` | Stops running service |
| `systemctl restart x` | Restarts service |
| `systemctl enable x` | Enable on boot |
| `systemctl disable x` | Disable from boot |
| `systemctl enable --now x` | Enable & start immediately |
| `systemctl mask x` | Prevent service from starting ever |
| `systemctl list-units` | Show loaded units |
| `systemctl list-unit-files` | Show all known units |
| `systemctl status` | General status overview |
| `systemctl is-active x` | Is service active? |
| `systemctl is-enabled x` | Is it enabled at boot? |
| `systemctl --failed` | Shows failed units |
| `systemctl reset-failed` | Clears failure status |

---

## 🚦System States
- `running`, `degraded`, `maintenance`, `starting`, `stopping`, `initializing`

---

## 📊 systemd-analyze Tools
| Command | Purpose |
|---------|---------|
| `systemd-analyze time` | Shows bootup time |
| `systemd-analyze blame` | Lists slow services |
| `systemd-analyze critical-chain` | Shows init dependency tree |
| `systemd-analyze security` | Reports on service-level security |
| `systemd-analyze plot > file.svg` | Visual boot timeline |

---

## 🧪 Lab Preparation
Before using labs:
```bash
setuplab_system  # Run this as regular user
```

---

## 🧠 systemctl vs sysctl
- `systemctl` → Manages `systemd` units
- `sysctl` → Modifies kernel parameters (e.g., networking)

---

## 📝 Notes
- Enable ≠ Start | Disable ≠ Stop
- Use `mask` to hard-disable services (links to `/dev/null`)
- Use `WantedBy` in unit file for auto-start with targets
