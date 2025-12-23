# 🔗 Linux CLI Notes: Hard & Soft Links

---

## 📂 What are Links?

Linux uses **links** to reference files:
- **Hard links**: point directly to the inode.
- **Soft links (symlinks)**: point to the file **pathname**.

---

## 🧱 Hard Links

### 🔸 Characteristics
- Share the **same inode number**.
- Direct link to the file data.
- Changes reflect across all hard links.
- Cannot link directories.
- Cannot cross file systems.

### 🔧 Create
```bash
ln original.txt hardlink.txt
```

### 🔍 Inspect
```bash
ls -li          # see inode numbers
```

---

## 🧵 Soft Links (Symbolic Links)

### 🔸 Characteristics
- Have their **own inode number**.
- Store the **path** to the target.
- Break if the target is moved/deleted.
- Can link to **directories** and **across file systems**.

### 🔧 Create
```bash
ln -s /path/to/original.txt symlink.txt
```

### 🔍 Inspect
```bash
ls -l           # shows -> path
ls -li          # different inode
```

---

## 🔁 Comparison Table

| Feature             | Hard Link              | Soft Link               |
|---------------------|------------------------|--------------------------|
| Inode               | Same as target         | Different                |
| File system         | Same only              | Cross-file allowed       |
| Link to dir         | ❌ Not allowed         | ✅ Allowed               |
| Broken when moved   | ❌ No                  | ✅ Yes                   |
| Use case            | Backup, duplication    | Shortcuts, redirection   |

---

## 🧪 Link Lab Summary

### 1. 📊 Inspect Inodes
```bash
ls -i /projects/shared/*
stat file
```

### 2. 🛠 Create Hard Links
```bash
sudo mkdir -p /mnt/hidden_sector/stuff
echo "Critical" > /mnt/hidden_sector/stuff/exploit_1.txt
sudo mkdir -p /mnt/hidden_sector/to_do
sudo ln /mnt/hidden_sector/stuff/exploit_1.txt /mnt/hidden_sector/to_do/exploit_1_hardlink.txt
```

### 3. 🧵 Create Soft Links
```bash
sudo ln -s /mnt/hidden_sector/recon_scripts/script1.sh /mnt/hidden_sector/stuff/script1_soft.sh
sudo ln -s /mnt/hidden_sector/recon_scripts/script1.sh /projects/shared/script1_soft.sh
sudo ln -s /mnt/hidden_sector/recon_scripts /projects/shared/recon_shortcut
```

### 4. 🧪 Test Broken Soft Links
```bash
find /projects/shared -xtype l        # find broken soft links
sudo rm broken_link && ln -s valid new_link
```

---

## 🧠 Final Thoughts

- **Hard links** are reliable but limited.
- **Soft links** are flexible but fragile.
- Don’t use root to extract archives containing symbolic links (security risk).
- Use `find` to locate or audit links regularly.
- Always verify link behavior after renaming or deleting original files.

---

