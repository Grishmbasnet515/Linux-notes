# 🐚 Bash Scripting Notes (Linux CLI)

## 📌 What is Bash?

- Bash = Bourne Again Shell
- Default shell on most Linux distributions and macOS.
- Command-line shell and scripting language.

---

## ✅ Why Use Bash?

- Pre-installed on Unix-based systems.
- Lightweight and fast.
- Powerful for:
  - Automating tasks
  - System administration
  - Software development

---

## 🔁 Commands in Bash

Common commands:
```
pwd, ls, cd, mkdir, touch, echo, cat, cp, mv, rm, env
```

---

## 💻 Bash Prompt (PS1)

Customize your shell prompt:
```bash
export PS1="\u@\h:\w\$ "
```

---

## 📄 What is a Bash Script?

- A text file with commands executed by Bash shell.
- Purpose: Automate tasks, combine commands.
- Start with:
```bash
#!/bin/bash
```

Run a script:
```bash
bash script.sh
./script.sh
chmod +x script.sh
```

---

## 🔤 Variables

```bash
name="John"
echo $name
```

- No space around `=`
- Use `$` to access value
- Rules: Letters, numbers, underscores; case-sensitive.

---

## 👤 User Input

```bash
read -p "Enter your name: " name
echo "Hello, $name!"
```

- `-s` for silent input (password)

---

## 💬 Comments

```bash
# This is a comment
: '
Multi-line comment
'
```

---

## 🔐 Quoting

```bash
echo 'Hello, $name'    # No expansion
echo "Hello, $name"    # Expands variable
echo "Today is $(date)"
```

---

## 🔄 Command Substitution

```bash
now=$(date)
echo "Current time is $now"
```

---

## 🚪 Exit Status

```bash
ls /nonexistent
echo $?  # Returns non-zero for error
```

Use `exit 1` in scripts for manual exit code.

---

## 🔁 Conditional Statements

```bash
if [ "$1" == "hello" ]; then
  echo "Hello!"
else
  echo "Not hello"
fi
```

### Comparison Operators

- Numeric: `-eq`, `-ne`, `-gt`, `-lt`, `-ge`, `-le`
- String: `==`, `!=`, `-z`, `-n`

---

## 📂 File Test Operators

```bash
-f FILE  # regular file
-d DIR   # directory
-e FILE  # exists
-r, -w, -x  # permissions
-s FILE  # not empty
```

---

## 🎯 Case Statements

```bash
case $1 in
  start) echo "Starting..." ;;
  stop) echo "Stopping..." ;;
  *) echo "Usage: $0 {start|stop}" ;;
esac
```

---

## 🔁 Loops

### For Loop

```bash
for i in 1 2 3; do
  echo $i
done
```

### While Loop

```bash
count=1
while [ $count -le 5 ]; do
  echo $count
  ((count++))
done
```

### Until Loop

```bash
until [ $count -gt 5 ]; do
  ...
done
```

---

## 🚦 Loop Control

- `break`: exit loop
- `continue`: next iteration

---

## 🔁 Nested Loops

```bash
for i in {1..3}; do
  for j in {1..3}; do
    echo "$i $j"
  done
done
```

---

## 🧩 Functions

```bash
greet() {
  echo "Hello, $1"
}
greet "Alice"
```

Use `return` for status:
```bash
return 0
```

---

## 📚 Arrays

```bash
fruits=("Apple" "Banana")
echo ${fruits[0]}
echo ${fruits[@]}
```

### Associative Arrays

```bash
declare -A user
user["name"]="Alice"
echo ${user["name"]}
```

---

## 🧵 String Manipulation

```bash
str="Hello, World!"
echo ${str:7:5}          # Output: World
echo ${str//World/Bash}  # Replace
```

---

## 📁 File Handling

### Reading:

```bash
while read line; do
  echo $line
done < file.txt
```

### Writing:

```bash
echo "New" > file.txt
echo "Append" >> file.txt
```

---

## 🔁 Redirection & Piping

```bash
ls -l > out.txt
cat file.txt | grep "search"
```

---

## 🐞 Debugging

```bash
set -x  # debug mode
set -e  # exit on error
set -u  # unset vars = error
```

---

## 🌐 Networking

```bash
ping google.com
curl example.com
wget file.zip
```

Check if website is up:
```bash
if curl -s --head http://example.com | grep "200 OK" > /dev/null; then
  echo "Up"
else
  echo "Down"
fi
```

---

## ⚠️ Handling Unexpected Events

```bash
trap "echo 'Interrupted'; exit" SIGINT
set -e
```

---

## 🌍 Environment Variables

```bash
echo $PATH
export MY_VAR="hi"
```

---

## 🧮 Command Line Args

```bash
echo $1     # first arg
echo $@     # all args
echo $#     # count of args
```

---

## 🧠 Tips

- Use `set -x`, `set -e`, `set -u`, `trap`
- Use comments and meaningful names
- Modular scripts with functions

