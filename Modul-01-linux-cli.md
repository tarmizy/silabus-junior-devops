# Modul 1 — Linux & Command Line

> **Durasi:** 2 Minggu | **Environment:** WSL2 Ubuntu
> **Prasyarat:** WSL2 sudah terinstall, terminal bisa dibuka

---

## Objektif

Setelah menyelesaikan modul ini, kamu mampu:

1. Navigasi filesystem Linux dengan lancar
2. Mengelola file permissions dan ownership
3. Memproses teks menggunakan pipeline command
4. Mengelola proses, user, dan package
5. Menjadwalkan task otomatis dengan cron

---

## Materi & Referensi

| Topik | Baca/Tonton |
|-------|-------------|
| Linux filesystem | [linuxjourney.com/lesson/the-filesystem](https://linuxjourney.com/lesson/the-filesystem) |
| File permissions | [linuxjourney.com/lesson/file-permissions](https://linuxjourney.com/lesson/file-permissions) |
| Text processing | [linuxjourney.com/lesson/stdout-standard-out-redirect](https://linuxjourney.com/lesson/stdout-standard-out-redirect) |
| Cron | `man crontab`, [crontab.guru](https://crontab.guru/) |

---

## Latihan 1.1 — Navigasi & Struktur Folder

### Deskripsi

Buat struktur folder project DevOps, generate file dummy, dan analisis menggunakan pipeline command.

### Langkah

```bash
# 1. Buat struktur folder
mkdir -p ~/devops-lab/{scripts,configs,logs,backup}

# 2. Verifikasi
tree ~/devops-lab
# Jika tree belum ada: sudo apt install tree -y
```

```bash
# 3. Generate 20 file .log dummy dengan isi random
cd ~/devops-lab/logs
for i in $(seq -w 1 20); do
  base64 /dev/urandom | head -n $((RANDOM % 100 + 10)) > "app-${i}.log"
done

# 4. Verifikasi file sudah dibuat
ls -lh ~/devops-lab/logs/
```

### Tugas

Kerjakan dengan **satu pipeline command** per soal (jangan pakai script/loop):

```bash
# A. Hitung total baris dari SEMUA file .log
# Hint: wc -l + tail
wc -l ~/devops-lab/logs/*.log | tail -1

# B. Tampilkan 3 file .log TERBESAR (by size)
# Hint: ls + sort + head
ls -lS ~/devops-lab/logs/*.log | head -3

# C. Tampilkan 3 file .log dengan BARIS TERBANYAK
# Hint: wc -l + sort + head
wc -l ~/devops-lab/logs/*.log | sort -rn | head -4
# (head -4 karena baris terakhir wc adalah total)

# D. Hitung total ukuran semua file .log dalam KB
du -sch ~/devops-lab/logs/*.log | tail -1

# E. Cari file .log yang isinya mengandung kata "a1b2" (atau pattern apapun)
grep -l "a1b2" ~/devops-lab/logs/*.log
```

### Kriteria Selesai

- [ ] Folder `~/devops-lab/{scripts,configs,logs,backup}` ada
- [ ] 20 file `.log` berhasil di-generate
- [ ] Semua 5 pipeline command (A–E) berhasil dijalankan dan outputnya benar

---

## Latihan 1.2 — File Permissions & User Management

### Deskripsi

Buat user baru, kelola group dan permissions, pahami perbedaan mode permission.

### Langkah

```bash
# 1. Buat user baru
sudo useradd -m -s /bin/bash devops-student

# 2. Set password
sudo passwd devops-student

# 3. Tambahkan ke group sudo
sudo usermod -aG sudo devops-student

# 4. Verifikasi
id devops-student
# Output harus menunjukkan groups: ... sudo
```

### Tugas

```bash
# A. Login sebagai devops-student
su - devops-student

# B. Buat file dan folder
mkdir ~/latihan-permission
touch ~/latihan-permission/rahasia.txt
echo "ini data rahasia" > ~/latihan-permission/rahasia.txt

# C. Keluar dari devops-student
exit

# D. Ubah ownership file ke user utamamu
sudo chown $(whoami):$(whoami) /home/devops-student/latihan-permission/rahasia.txt

# E. Verifikasi ownership berubah
ls -la /home/devops-student/latihan-permission/
```

Buat file `~/devops-lab/docs/permissions-explained.md` yang menjelaskan:

```markdown
# Catatan File Permissions

## chmod 755 vs 644
- `755` (rwxr-xr-x): ...jelaskan...
- `644` (rw-r--r--): ...jelaskan...

## Kapan pakai yang mana?
- File script (.sh): ...
- File konfigurasi: ...
- Folder: ...

## Special permissions
- Sticky bit (1xxx): ...
- SUID (4xxx): ...
- SGID (2xxx): ...
```

### Kriteria Selesai

- [ ] User `devops-student` berhasil dibuat dan bisa login
- [ ] User masuk group `sudo`
- [ ] Ownership file berhasil diubah
- [ ] File `permissions-explained.md` ditulis dengan penjelasan sendiri

---

## Latihan 1.3 — Text Processing Pipeline

### Deskripsi

Gunakan kombinasi `grep`, `awk`, `sed`, `sort`, `uniq` untuk mengolah data dari log file.

### Persiapan

```bash
# Generate sample log file (format mirip syslog)
cat > ~/devops-lab/logs/sample-syslog.log << 'LOGEOF'
Aug 10 08:01:23 server1 sshd[1234]: Accepted publickey for admin from 192.168.1.10
Aug 10 08:02:45 server1 nginx[5678]: GET /api/users 200 0.023s
Aug 10 08:02:46 server1 nginx[5678]: GET /api/products 200 0.045s
Aug 10 08:03:01 server1 cron[9012]: (root) CMD (/usr/local/bin/backup.sh)
Aug 10 08:05:12 server1 sshd[1234]: Failed password for root from 10.0.0.5
Aug 10 08:05:13 server1 sshd[1234]: Failed password for root from 10.0.0.5
Aug 10 08:05:14 server1 sshd[1234]: Failed password for admin from 10.0.0.6
Aug 10 08:06:00 server1 nginx[5678]: POST /api/login 401 0.012s
Aug 10 08:06:30 server1 nginx[5678]: GET /api/users 200 0.034s
Aug 10 08:07:00 server1 nginx[5678]: GET /api/products 500 1.234s
Aug 10 08:07:01 server1 nginx[5678]: GET /api/products 500 2.100s
Aug 10 08:08:00 server1 nginx[5678]: GET /api/users 200 0.019s
Aug 10 08:09:15 server1 sshd[1234]: Failed password for root from 10.0.0.5
Aug 10 08:10:00 server1 nginx[5678]: DELETE /api/users/5 403 0.005s
Aug 10 08:11:00 server1 nginx[5678]: GET /health 200 0.001s
Aug 10 08:12:00 server1 nginx[5678]: GET /api/users 200 0.022s
Aug 10 08:13:00 server1 sshd[1234]: Failed password for root from 10.0.0.5
Aug 10 08:14:00 server1 nginx[5678]: PUT /api/users/3 200 0.089s
LOGEOF
```

### Tugas

Selesaikan setiap soal dengan **satu pipeline command**:

```bash
# A. Hitung berapa kali "Failed password" muncul
grep -c "Failed password" ~/devops-lab/logs/sample-syslog.log

# B. Tampilkan IP yang paling sering gagal login, diurutkan dari terbanyak
grep "Failed password" ~/devops-lab/logs/sample-syslog.log | \
  grep -oP 'from \K[\d.]+' | \
  sort | uniq -c | sort -rn

# C. Tampilkan semua URL unik yang diakses nginx
grep "nginx" ~/devops-lab/logs/sample-syslog.log | \
  awk '{print $7}' | \
  sort -u

# D. Hitung distribusi HTTP status code (200, 401, 403, 500)
grep "nginx" ~/devops-lab/logs/sample-syslog.log | \
  awk '{print $8}' | \
  sort | uniq -c | sort -rn

# E. Tampilkan request yang response time > 1 detik
grep "nginx" ~/devops-lab/logs/sample-syslog.log | \
  awk '{gsub("s","",$9); if ($9 > 1.0) print $0}'

# F. Ganti semua IP "10.0.0.5" menjadi "[BLOCKED-IP]" dan simpan ke file baru
sed 's/10\.0\.0\.5/[BLOCKED-IP]/g' ~/devops-lab/logs/sample-syslog.log \
  > ~/devops-lab/logs/sanitized-syslog.log
```

### Tantangan Bonus

```bash
# Buat one-liner yang menghasilkan mini-report:
echo "=== LOG REPORT ===" && \
echo "Total lines: $(wc -l < ~/devops-lab/logs/sample-syslog.log)" && \
echo "Failed logins: $(grep -c 'Failed password' ~/devops-lab/logs/sample-syslog.log)" && \
echo "Server errors (5xx): $(grep 'nginx' ~/devops-lab/logs/sample-syslog.log | grep -c ' 500 ')" && \
echo "=== Top attacker IPs ===" && \
grep "Failed password" ~/devops-lab/logs/sample-syslog.log | grep -oP 'from \K[\d.]+' | sort | uniq -c | sort -rn
```

### Kriteria Selesai

- [ ] Semua 6 pipeline (A–F) berhasil menghasilkan output yang benar
- [ ] Bisa menjelaskan fungsi setiap command dalam pipeline
- [ ] Bonus report one-liner berhasil dijalankan

---

## Latihan 1.4 — Cron Job & Automation

### Deskripsi

Buat script maintenance otomatis dan jadwalkan dengan cron.

### Langkah

```bash
# 1. Buat script cleanup
cat > ~/devops-lab/scripts/cleanup.sh << 'SCRIPT'
#!/bin/bash
set -euo pipefail

LOG_DIR="$HOME/devops-lab/logs"
DAYS_OLD=7
CLEANUP_LOG="$HOME/devops-lab/backup/cleanup.log"
TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')

# Cari dan hapus file .log lebih tua dari $DAYS_OLD hari
DELETED=$(find "$LOG_DIR" -name "*.log" -type f -mtime +$DAYS_OLD -print -delete 2>/dev/null)

if [ -n "$DELETED" ]; then
  echo "[$TIMESTAMP] Deleted files:" >> "$CLEANUP_LOG"
  echo "$DELETED" >> "$CLEANUP_LOG"
else
  echo "[$TIMESTAMP] No files older than $DAYS_OLD days found." >> "$CLEANUP_LOG"
fi
SCRIPT

# 2. Beri execute permission
chmod +x ~/devops-lab/scripts/cleanup.sh
```

### Tugas

```bash
# A. Test jalankan manual dulu
~/devops-lab/scripts/cleanup.sh

# B. Cek log cleanup
cat ~/devops-lab/backup/cleanup.log

# C. Daftarkan ke cron — jalan setiap hari jam 02:00
crontab -e
# Tambahkan baris:
# 0 2 * * * /home/USERNAMEMU/devops-lab/scripts/cleanup.sh

# D. Verifikasi cron terdaftar
crontab -l

# E. Untuk testing cepat, ubah schedule ke setiap menit:
# * * * * * /home/USERNAMEMU/devops-lab/scripts/cleanup.sh

# F. Tunggu 2 menit, cek apakah cleanup.log bertambah:
tail -5 ~/devops-lab/backup/cleanup.log

# G. Kembalikan schedule ke jam 02:00, atau hapus jika sudah yakin berjalan
```

### Tugas Tambahan — System Info Script

Buat script `~/devops-lab/scripts/sysinfo.sh` yang menampilkan:

```
============================================
  SYSTEM INFO - 2026-08-25 14:30:00
============================================
  Hostname : my-pc
  OS       : Ubuntu 24.04
  Kernel   : 5.15.xxx
  Uptime   : 2 days, 3 hours
--------------------------------------------
  CPU Usage: 23%
  Memory   : 4.2G / 16G (26%)
  Disk /   : 45G / 100G (45%)
--------------------------------------------
  Top 5 Processes by Memory:
  PID   MEM%  COMMAND
  1234  5.2%  docker
  5678  3.1%  node
  ...
============================================
```

Hints:
- Hostname: `hostname`
- OS: `lsb_release -d` atau `cat /etc/os-release`
- Kernel: `uname -r`
- Uptime: `uptime -p`
- CPU: `top -bn1 | grep "Cpu(s)"` lalu parse
- Memory: `free -h`
- Disk: `df -h /`
- Top proses: `ps aux --sort=-%mem | head -6`

### Kriteria Selesai

- [ ] `cleanup.sh` berjalan tanpa error
- [ ] Cron job terdaftar (`crontab -l`)
- [ ] `cleanup.log` menunjukkan bukti cron pernah berjalan
- [ ] `sysinfo.sh` menampilkan info sistem dengan format rapi
- [ ] Kedua script menggunakan `set -euo pipefail`

---

## Checklist Akhir Modul 1

- [ ] Bisa navigasi filesystem tanpa ragu (`cd`, `ls`, `find`, `locate`)
- [ ] Paham permission (`rwx`, octal, `chmod`, `chown`)
- [ ] Bisa membangun pipeline `grep | awk | sort | uniq` untuk analisis log
- [ ] Bisa membuat dan menjadwalkan script Bash via cron
- [ ] Semua script tersimpan di `~/devops-lab/scripts/` dan sudah di-push ke GitHub
