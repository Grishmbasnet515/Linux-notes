
# 🐧 Linux CLI Notes: Package Management (L4EH - 2024–2025)

## 📜 Part 0: History and Origins
- **Unix (1969)**: Ken Thompson & Dennis Ritchie (Bell Labs); C created for building Unix.
- **GNU Project (1984)**: Richard Stallman – Free Software movement (Emacs, GnuCC, etc.)
- **Linux (1991)**: Linus Torvalds wrote the Linux Kernel using GNU tools.

---

## 📦 Part 1: Package Management Concepts

### ❗ Why Use Package Managers?
- Handles **package dependency hell**.
- Automates **installation**, **upgrades**, and **removal** of packages.
- Keeps track of dependencies and disk cleanup (`autoremove`).

---

## 🧰 Part 2a: APT (Advanced Packaging Tool)

### 🔹 Useful APT Commands
```bash
apt list --installed         # Show installed packages
apt list --upgradeable       # Show upgradable packages
apt upgrade                  # Upgrade packages (no removals)
apt full-upgrade             # Upgrade + remove conflicting packages
apt autoremove               # Remove unnecessary packages
apt update                   # Sync local list with repositories
```

### 📘 Package Management
```bash
apt show <package>           # Info about a package
apt install <package>        # Install a package
apt remove <package>         # Remove but keep config
apt purge <package>          # Remove package & configs
```

### 📍 Where does APT get packages from?
- Configuration file: `/etc/apt/sources.list`
- Line types:
  - `deb`: binary packages
  - `deb-src`: source code
  - `non-free`, `contrib`: license information

---

## ⚙️ Part 2b: DPKG (APT’s Engine)

### 📌 About DPKG
- Low-level package manager.
- No dependency resolution (manual installation only).

### 🔍 Useful DPKG Commands
```bash
dpkg -i <package.deb>        # Install a .deb file
dpkg -r <package>            # Remove a package
dpkg -P <package>            # Purge (remove + config)
dpkg -l                     # List all installed packages
dpkg -S <file>              # Find package owning a file
```

---

## 🚀 Part 3: Snap

### 📦 About Snap
- Ubuntu-based, available on many distros.
- Apps are called **snaps**.
- ONE central repository only.

### 🔧 Snap Commands
```bash
snap list                    # List installed snaps
snap refresh --list         # Show updates
snap refresh                # Update snaps
snap install <snapname>     # Install a snap
snap remove <snapname>      # Remove a snap
snap run <snapname>         # Run a snap
```

---

## 🛠️ Part 4: Flatpak

### 📘 About Flatpak
- Distro-independent.
- Can install apps **without root** (when configured with `--user`).
- Like Docker for apps.

### 📦 Flatpak Commands
```bash
flatpak remote-add repo-alias <repo-url>       # Add remote (root)
flatpak remote-add --user repo-alias <url>     # Add remote (user)
flatpak update                                 # Sync package list
flatpak search <term>                          # Search apps
flatpak install <appname>                      # Install app
flatpak remove <appname>                       # Uninstall app
flatpak run <full.app.id>                      # Run app (need full ID)
```

---

## 🧪 Summary: Package Manager Comparison

| Manager | Uses Dependencies | Requires Root | GUI Optional | Common Distros     |
|--------|--------------------|---------------|--------------|--------------------|
| APT    | ✅ Yes             | ✅ Often      | ❌ CLI focus | Debian, Ubuntu     |
| DPKG   | ❌ Manual          | ✅ Yes        | ❌ CLI only  | Debian             |
| Snap   | ✅ Yes             | ✅ Yes        | ✅ Optional  | Ubuntu, Debian     |
| Flatpak| ✅ Yes             | ❌ Optional   | ✅ Optional  | Any (Distro-agnostic) |
