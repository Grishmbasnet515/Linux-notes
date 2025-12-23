# 🧵 Linux CLI Notes: Terminal Multiplexers (Screen, Tmux, Zellij)

---

## 📦 What is a Terminal Multiplexer?

A terminal multiplexer allows you to:
- Run multiple terminal sessions from a single window
- Detach from sessions and resume them later
- Split your terminal into multiple panes
- Improve multitasking and session management

---

## 🖥️ GNU Screen

### ✅ Features
- Run multiple shells in one terminal
- Keep programs running after disconnecting
- Resume with all windows and processes intact

### 🔧 Installation
```bash
sudo apt update
sudo apt install screen
screen --version
```

### 🚀 Usage
- Start: `screen`
- Named session: `screen -S mySession`
- Detach: `Ctrl + A`, then `D`
- Reattach: `screen -r [name]`
- List sessions: `screen -ls`

### 🧠 Windows & Panes
- New window: `Ctrl + A`, then `C`
- Switch windows: `Ctrl + A`, `N` (next), `P` (previous)
- List windows: `Ctrl + A`, `"`
- Rename window: `Ctrl + A`, `Shift + A`
- Split screen: `Ctrl + A`, `|` (vertical), `S` (horizontal)
- Navigate: `Ctrl + A`, `Tab`
- Close pane: `Ctrl + A`, `K`

### ❌ Exit & Kill
- Exit window: `exit`
- Kill session: `Ctrl + A`, `K`

---

## 🔲 Tmux (Terminal MUltipleXer)

### ✅ Features
- Similar to screen but with better customization
- Active community and support
- Easy scripting, pane splitting, and themes

### 🔧 Installation
```bash
sudo apt update
sudo apt install tmux
tmux -V
```

### 🚀 Usage
- Start: `tmux`
- Named session: `tmux new -s mySession`
- Detach: `Ctrl + B`, then `D`
- Reattach: `tmux attach -t mySession`
- List sessions: `tmux ls`

### 🧠 Windows & Panes
- New window: `Ctrl + B`, `C`
- Switch: `Ctrl + B`, `N` / `P`
- Rename: `Ctrl + B`, `,`
- List: `Ctrl + B`, `W`
- Horizontal split: `Ctrl + B`, `"`
- Vertical split: `Ctrl + B`, `%`
- Navigate: `Ctrl + B`, Arrow keys
- Resize: `Ctrl + B`, `: resize-pane -D 10`
- Close: `Ctrl + B`, `x`

### ❌ Kill
- Kill session: `Ctrl + B`, `&` or `tmux kill-session -t name`
- Kill all: `tmux kill-server`

---

## 🌈 Zellij

### ✅ Features
- Modern UI with visual feedback
- Tabs, panes, sessions
- Plugin support and YAML layout system

### 🔧 Installation
```bash
# Can use package manager or manual install
zellij --version
```

### 🚀 Usage
- Start: `zellij`
- Detach: `Ctrl + o`, `d`
- Reattach: `zellij attach`
- List: `zellij list-sessions`

### 🧠 Tabs & Panes
- New tab: `Ctrl + t`
- Rename tab: `Ctrl + t`, `r`
- Switch: `Ctrl + t`, Arrow keys
- Close tab: `Ctrl + t`, `x`
- New pane: `Ctrl + p`, `n`
- Navigate: `Ctrl + p`, Arrow keys
- Resize: `Alt + [ ]`, Arrow keys
- Close pane: `Ctrl + p`, `x`

### 🧱 Layouts
- Start with layout: `zellij --layout compact`
- Save layout: `zellij --action dump-layout > layout.kdl`
- Load saved layout: `zellij --layout layout.kdl`

---

