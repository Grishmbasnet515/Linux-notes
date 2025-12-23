# 🐚 Linux CLI Notes: Zsh & Fish Shells — L4EH 2024–2025

---

## 🧠 What is a Shell?

A **shell** is a program that lets users interact with the operating system via commands. It interprets and runs commands typed into the terminal.

Common Shells:
- `sh` – Bourne Shell
- `bash` – Bourne Again Shell
- `zsh` – Z Shell
- `fish` – Friendly Interactive Shell

---

## ⚙️ Zsh (Z Shell)

### ✅ Features:
- Extends `bash` with more scripting features
- Advanced tab-completion
- Path expansion
- Spelling correction
- Plugin support via frameworks like **Oh My Zsh**
- Custom prompts and themes (e.g., `agnoster`, `powerlevel10k`)

### 📦 Install & Configure
```bash
sudo apt install zsh
chsh -s $(which zsh)      # Set Zsh as default shell
```

### 🌟 Oh My Zsh
Framework for managing zsh configuration
```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

Themes: Choose from `~/.oh-my-zsh/themes/`

Plugins (edit `~/.zshrc`):
```bash
plugins=(git docker kubectl)
```

Apply config:
```bash
source ~/.zshrc
```

---

## 🐠 Fish (Friendly Interactive Shell)

### ✅ Features:
- User-friendly and interactive
- Syntax highlighting
- Autosuggestions
- Tab completions out of the box
- Web-based configuration UI

### 📦 Install & Use
```bash
sudo apt install fish
chsh -s $(which fish)      # Set fish as default shell
```

### 🧠 Key Differences from Bash/Zsh:
- No `$` before variable in assignment
```fish
set name Grishma
echo $name
```

- Functions
```fish
function greet
  echo Hello $argv
end
```

- `fish_config` launches browser GUI to configure shell

---

## 🧪 Summary Comparison

| Feature              | Zsh                         | Fish                         |
|----------------------|-----------------------------|------------------------------|
| Scripting Syntax     | Bash-compatible             | Unique syntax                |
| Autocompletion       | Yes (extensible)            | Yes (built-in)               |
| Syntax Highlighting  | With plugins/themes         | Built-in                     |
| Config Location      | `~/.zshrc`                  | `~/.config/fish/config.fish` |
| Web Config UI        | ❌                          | ✅ (`fish_config`)           |
| Plugin Support       | Extensive (Oh My Zsh)       | Limited                      |
| Beginner Friendly    | Moderate                    | High                         |

---

