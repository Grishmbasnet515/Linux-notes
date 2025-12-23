
# ✍️ Linux CLI Notes: Text Editors — L4EH 2024–2025

## 📄 Part 1: Viewing and Creating Text Files (Command Line)

### 🔍 View File Content
```bash
cat /path/to/file           # Output file content
more /path/to/file          # View content page by page
less /path/to/file          # More powerful; supports search (use `/`)
```

### 📝 Create and Append Text
```bash
echo "I am a banana" > secret.txt         # Create file
echo "I like ice cream" >> secret.txt     # Append to file
```

### 🔁 Use `tee` to Duplicate Output
```bash
cat /etc/passwd | tee -a secret.txt | grep bash
```

---

## 🔧 Part 2: Command-Line Editors

### 🔸 ed – The Classic Line Editor
Commands (in `ed`):
- `a` – Add line(s)
- `i` – Insert before current line
- `d` – Delete current line
- `p` – Print current line
- `,p` – Print all lines
- `w` – Write/save file
- `q` – Quit
- `1,$s/old/new/g` – Replace all `old` with `new`

---

## 🖥️ Part 2a: nano – Beginner-Friendly CLI Editor

### 🔹 Basic Commands
- `CTRL + G` – Help
- `CTRL + X` – Exit
- `CTRL + W` – Where is (search)
- `CTRL + O` – Save
- `CTRL + K` – Cut
- `ALT + 6` – Copy
- `CTRL + U` – Paste

### ⚙️ Customization: `~/.nanorc`
```bash
set autoindent
set linenumbers
set constantshow
set indicator
set tabsize 4
unset tabstospaces
```

---

## ⚡ Part 2b: vim – Power User’s Editor

### 🧭 Modes
- **Normal**: Navigate (`ESC`)
- **Insert**: Edit text (`i`, `a`)
- **Visual**: Select (`v`, `V`)
- **Command**: Run commands (`:`)

### 🕹 Navigation (Normal Mode)
- `h/j/k/l` – Move left/down/up/right
- `w/b` – Word forward/backward
- `0/$` – Start/end of line
- `gg/G` – Start/end of file
- `:5` – Go to line 5

### ✍️ Edit (Insert Mode)
- `i`, `a` – Insert before/after cursor
- `x` – Delete char
- `dd` – Delete line
- `yy` – Copy line
- `p/P` – Paste after/before
- `u` / `CTRL+R` – Undo/redo

### 🔍 Search & Replace
```vim
/word             # Search
:s/old/new/g      # In-line replace
:%s/old/new/g     # Full file replace
```

### 💾 Save/Quit (Command Mode)
```vim
:w                # Save
:q                # Quit
:wq               # Save and quit
:q!               # Quit without saving
```

---

## 🧠 Part 2c: emacs – Highly Customizable Editor

### 🔹 Navigation
- `CTRL + F/B/N/P` – Right/Left/Next/Prev Line
- `ALT + F/B` – Forward/Back Word
- `CTRL + A/E` – Line start/end
- `ALT + </>` – Start/End of file

### 🖋 Editing
- Type to insert
- `CTRL + D` – Delete char
- `ALT + D` – Delete word
- `CTRL + K/Y` – Kill/Paste line
- `CTRL + _` – Undo
- `CTRL + /` – Redo
- `ESC %` – Search & replace

### 🪟 Split Windows
- `CTRL + X 2` – Horizontal split
- `CTRL + X 3` – Vertical split
- `CTRL + X o` – Next window
- `CTRL + X 0` – Close window

---

## 🧑‍💻 Part 2d: micro – Modern Text Editor for CLI

### 🧭 Navigation
- Arrow keys
- `CTRL + ←/→` – Word navigation
- `CTRL + ↑/↓` – Scroll screen
- `CTRL + L` – Go to line
- `CTRL + F` – Search

### ✍️ Editing
- `CTRL + K` – Cut line
- `CTRL + V` – Paste
- `CTRL + C` – Copy
- `CTRL + Z/Y` – Undo/Redo

### 🪟 Window Splitting
```bash
CTRL + E hsplit         # Horizontal split
CTRL + E vsplit         # Vertical split
CTRL + E open <file>    # Open file in split
CTRL + E > term         # Open terminal
CTRL + W                # Switch window
CTRL + Q                # Quit split
```

### 🗂 Tabs & Files
- `CTRL + T` – New tab
- `CTRL + O` – Save as
- `ALT + , / .` – Prev/Next tab

### ⚙️ Config: `~/.config/micro/settings.json`
```json
{
  "ruler": false,
  "autosu": true
}
```

---

