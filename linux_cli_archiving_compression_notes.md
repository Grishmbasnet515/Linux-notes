
# 🗜️ Archiving and Compression Lab (L4EH, 2024-2025)

## 📚 Objectives
Learn to:
- Archive & compress files using various Linux tools
- Compare compression ratios
- Split and reassemble large files
- Handle multi-part archives securely

---

## 🧰 Essential Tools

| Tool     | Command                             | Notes |
|----------|--------------------------------------|-------|
| `tar`    | `tar -cf file.tar dir/`              | Archive only |
|          | `tar -tf file.tar`                   | List contents |
|          | `tar -xf file.tar -C /path`          | Extract |
| `gzip`   | `gzip file` / `gunzip file.gz`       | Fastest |
| `bzip2`  | `bzip2 file` / `bunzip2 file.bz2`    | Better compression, slower |
| `xz`     | `xz file` / `unxz file.xz`           | Best compression, resource heavy |
| `zip`    | `zip -r archive.zip dir/`            | Windows compatible |
|          | `unzip archive.zip`                  | Extract |
| `7z`     | `7z a archive.7z dir/`               | Versatile, encrypted, supports multipart |
|          | `7z x archive.7z -o/target`          | Extract |
| `rar`    | `rar a archive.rar file(s)`          | Proprietary, encrypted support |
|          | `unrar x archive.rar`                | Extract |

---

## 🗂️ Archiving Examples

```bash
# Create TAR archive
tar -cf archive.tar syndicate_compression_lab

# View archive contents
tar -tf archive.tar

# Extract to directory
mkdir /opt/extracted_tar
tar -xf archive.tar -C /opt/extracted_tar
```

---

## 📦 Compression Examples

```bash
# gzip
gzip archive.tar
gunzip archive.tar.gz

# bzip2
bzip2 archive.tar
bunzip2 archive.tar.bz2

# xz
xz archive.tar
unxz archive.tar.xz
```

---

## 🧳 Zip, 7z, Rar

```bash
# ZIP
zip -r lab.zip syndicate_compression_lab
unzip lab.zip -d /opt/extracted_zip

# 7z
7z a lab.7z syndicate_compression_lab
7z x lab.7z -o/opt/extracted_7z

# RAR
rar a lab.rar /opt/syndicate_compression_lab/*
unrar x lab.rar /opt/extracted_rar
```

---

## 📊 Compare Compression Ratios

```bash
gzip -k largefile.bin
bzip2 -k largefile.bin
xz -k largefile.bin
zip largefile.zip largefile.bin
7z a largefile.7z largefile.bin
rar a largefile.rar largefile.bin

ls -lh largefile.*
```

---

## 📁 Archive + Compression

```bash
tar -czf syndicate.tar.gz /opt/syndicate_compression_lab
tar -cjf syndicate.tar.bz2 /opt/syndicate_compression_lab
tar -cJf syndicate.tar.xz /opt/syndicate_compression_lab
7z a syndicate.tar.7z /opt/syndicate_compression_lab  # Not native to tar
```

---

## 🧬 Splitting Files

```bash
split -b 5M largefile.bin largefile_part_
cat largefile_part_* > largefile_reassembled.bin
cmp largefile.bin largefile_reassembled.bin  # Check integrity
```

---

## 📤 Multi-Part Archives

### 7z
```bash
7z a -v20m large_test_file.7z large_test_file.bin
7z x large_test_file.7z.001 -o/opt/extracted_large_test
```

### RAR
```bash
rar a -v5m large_test_file.rar large_test_file.bin
unrar x large_test_file.part1.rar /opt/extracted_rar_parts
```

### ZIP (manual split)
```bash
zip large_test_file.zip large_test_file.bin
split -b 30M large_test_file.zip large_test_file.zip.part_
cat large_test_file.zip.part_* > large_test_file_combined.zip
unzip large_test_file_combined.zip -d /opt/extracted_zip_parts
```

---

## 🔐 Encryption & Security Tips

- Encrypt tar with OpenSSL:
```bash
tar -czvf - /opt/syndicate | openssl enc -e -aes256 -out secure.tar.gz.enc
```

- Decrypt:
```bash
openssl enc -d -aes256 -in secure.tar.gz.enc | tar xzvf -
```

- Verify checksum:
```bash
sha256sum secure.tar.gz.enc
```

---

## 🧠 Quiz Tips

- `tar` does **not support `.7z`** natively.
- `zip` does **not reliably support multipart**.
- Always `tar` before using `7z` to preserve ownership metadata.
