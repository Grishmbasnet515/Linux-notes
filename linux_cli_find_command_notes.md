
# Advanced Find Command Notes (L4EH)

## 📁 Filesystem Hierarchy Standard (FHS)
- **Definition**: Standard defining directory structure/content in Unix systems.
- **Main Directories**:
  - `/`: Root of filesystem
  - `/bin`, `/sbin`: Essential command binaries, now often soft links to `/usr/bin` and `/usr/sbin`
  - `/etc`: Config files (e.g., `/etc/passwd`)
  - `/home`, `/root`: User and root directories
  - `/usr`: Secondary hierarchy for user-installed software
  - `/var`: Logs, temp, dynamic data

## 🔍 Find Command Basics
- **Syntax**: `find [path] [expression]`
- **Example**: `find / -name "readme.txt"`

### Common Options
- `-type [f|d|l|b|c|s|p]`
- `-name`, `-iname`: Match name (case-sensitive / insensitive)
- `-perm`: Match permissions (e.g., `/4000`, `4755`)
- `-exec CMD {} \;`: Execute CMD on each result
- `-print0 | xargs -0`: Safe for filenames with spaces

## 🔎 Examples of Use Cases
- **All .txt in /home**: `find /home -name "*.txt"`
- **All directories in /usr**: `find /usr -type d`
- **Symbolic links in /usr/local**: `find /usr/local -type l`

## 🔒 File Permission Searches
- **Setuid**: `find / -perm /4000`
- **Setgid**: `find / -perm /2000`
- **Sticky bit**: `find / -perm /1000`
- **World writable**: `find / -perm -o=w`
- **Files with exact permission**: `find / -perm 644`
- **Files without execute**: `find / -type d ! -perm /u=x`
- **Setuid/Setgid non-executables**: `find / -type f ! -executable \( -perm /u=s -o -perm /g=s \)`

## 🔁 Links
- **Find symbolic links**: `find / -type l`
- **Dead symbolic links**: `find / -xtype l`
- **Hard links to a file**: `find / -samefile /path/to/file`
- **Files with 2+ hard links**: `find / -type f -links +1`
- **Dirs with 1 subdir**: `find / -type d -links 3`

## 🧪 Regex in Find
- **Options**: `-regex`, `-iregex`, `-regextype posix-extended`
- **Examples**:
  - `.txt files`: `find / -regex ".*\.txt$"`
  - Files with digits: `find / -regex ".*[0-9].*"`
  - .conf/.cfg: `find /etc -regex ".*\.(conf|cfg)$"`

## ⚙️ Exec & xargs
- **Delete**: `find /tmp -name "*.tmp" -exec rm {} \;`
- **List**: `find /etc -name "*.conf" -exec ls -l {} \;`
- **Tar**: `find /home -name "*.txt" -exec tar -rvf archive.tar {} \;`
- **xargs alternative**: `find / -name "*.txt" -print0 | xargs -0 cat`

## 🧼 System Admin Use Cases
- **Clean /tmp (7+ days)**: `find /tmp -type f -mtime +7 -delete`
- **Audit setuid in /usr/bin**: `find /usr/bin -perm /u=s`
- **Audit writable configs**: `find /etc -perm -o=w`
- **Clean dead links in /usr/local**: `find /usr/local -xtype l -delete`

## 🚫 Limitations of Find
- No support for **ACLs**: Use `getfacl -Rs /`
- Does **not look inside files**: Use `grep -r`, `grep -R` to follow symlinks

## 🧪 Lab Setup Tip
- Run `setuplab_findregex` as regular user before advanced exercises

---
**✅ Tip**: Use `-ok` instead of `-exec` to confirm dangerous operations:
```bash
find / -name "*.danger" -ok rm {} \;
```
