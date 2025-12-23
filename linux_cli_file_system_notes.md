# 🗂️ Linux CLI Notes: File Systems

---

## 🧪 Mission 1: Data Injection & Monitoring

### ➤ Append user input to a file and count lines
```bash
cat | tee -a syndicate_list.txt | wc -l
```
- `tee -a` appends data
- `Ctrl + D` to end input

---

## 🧵 Mission 2: Unpacking Intelligence

### ➤ Decompress and read README.gz
```bash
gunzip -c /usr/share/doc/gzip/README.gz | less
```

### ➤ Alternative: Use zless and echo shell expansion
```bash
zless /usr/share/doc/gzip/README.gz
echo /usr/bin/z*
```

---

## 🔍 Mission 3: Surveillance on /dev/

### ➤ List device types
```bash
ls -l /dev
```

### ➤ Create a named pipe
```bash
mkfifo /tmp/blackline_pipe
ls -l /tmp/blackline_pipe
stat /tmp/blackline_pipe
```

---

## 🎲 Mission 4: Randomized Payloads

### ➤ Extract 10 MB of random data
```bash
dd if=/dev/urandom of=/tmp/payload.bin bs=1M count=10
ls -lh /tmp/payload.bin
```

---

## 💽 Mission 5: Infiltrating Hardware

### ➤ Check SCSI devices
```bash
ls /sys/class/scsi_device/
lsscsi -l
```

### ➤ Rescan new disk
```bash
echo 1 > /sys/class/scsi_device/host0/device/rescan
```

### ➤ Mount new partition
```bash
sudo mkdir -p /mnt/hidden_sector
sudo mount /dev/sdb1 /mnt/hidden_sector
```

### ➤ Add entry to /etc/fstab
```
UUID=28ad4be5-3768-4637-839b-53f0ec4a3813 /mnt/hidden_sector ext4 defaults 0 2
```

---

## 🔗 Mission 6: Symbolic Shadows

### ➤ Create and rename symbolic link
```bash
ln -s /usr/bin/vim.basic ~/cipher
mv ~/cipher ~/cipher_edit
~/cipher_edit
```

### ➤ Modify PATH
```bash
export PATH=$HOME:$PATH
```

---

## 👁️ Mission 7: File System Espionage

### ➤ Create image file and format to FAT12
```bash
dd if=/dev/zero of=~/shadow_image.img bs=1M count=2
mkfs.vfat -F 12 ~/shadow_image.img
```

### ➤ Mount as loop device
```bash
sudo mount -o loop ~/shadow_image.img /mnt
ls -l /mnt
```

### ➤ Copy /etc and inspect
```bash
cp -r /etc /mnt
df
umount /mnt
xxd ~/shadow_image.img | less
```

---

## 🔍 Mission 8: Pattern Recognition

### ➤ Search readable strings for keywords
```bash
strings ~/shadow_image.img | grep shadow
```

---

