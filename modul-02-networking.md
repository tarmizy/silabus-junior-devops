# Modul 2 — Networking Fundamentals

> **Durasi:** 1 Minggu | **Environment:** WSL2 Ubuntu
> **Prasyarat:** Modul 1 selesai

---

## Objektif

Setelah menyelesaikan modul ini, kamu mampu:

1. Menjelaskan model OSI/TCP-IP dan fungsi tiap layer
2. Melakukan DNS lookup dan troubleshooting
3. Membaca HTTP request/response secara detail
4. Mengidentifikasi port dan proses yang listening
5. Mengkonfigurasi firewall dasar dan local DNS

---

## Latihan 2.1 — DNS Investigation

### Deskripsi

Trace DNS resolution dari beberapa domain dan pahami cara kerja resolusi nama.

### Persiapan

```bash
sudo apt install dnsutils -y   # install dig & nslookup
```

### Tugas

```bash
# A. Lakukan DNS lookup untuk 5 domain berikut
# Catat: IP address, record type, TTL, name server
for domain in google.com github.com cloudflare.com nginx.org ubuntu.com; do
  echo "=== $domain ==="
  dig $domain +short
  echo ""
done

# B. Lihat detail lengkap (ANSWER section, AUTHORITY, TTL)
dig google.com

# C. Query specific record types
dig google.com MX        # Mail server
dig google.com NS        # Name servers
dig google.com TXT       # TXT records (SPF, verification)
dig google.com AAAA      # IPv6 address

# D. Trace full DNS resolution path
dig google.com +trace

# E. Gunakan nslookup sebagai alternatif
nslookup github.com
nslookup -type=MX github.com

# F. Cek DNS resolver yang sedang dipakai
cat /etc/resolv.conf
```

### Deliverable

Buat file `~/devops-lab/docs/dns-report.md`:

```markdown
# DNS Investigation Report

## Domain: google.com
- **A Record:** 142.250.x.x
- **TTL:** 300 seconds
- **Name Servers:** ns1.google.com, ns2.google.com, ...
- **MX Records:** ...
- **Catatan:** ...

## Domain: github.com
...

(ulangi untuk semua 5 domain)

## Apa yang saya pelajari
- DNS TTL artinya...
- Perbedaan A vs CNAME vs MX...
- dig +trace menunjukkan...
```

### Kriteria Selesai

- [ ] 5 domain berhasil di-lookup dengan `dig` dan `nslookup`
- [ ] Bisa menjelaskan perbedaan A, CNAME, MX, NS, TXT record
- [ ] File `dns-report.md` lengkap dengan penjelasan sendiri

---

## Latihan 2.2 — HTTP Deep Dive

### Deskripsi

Inspect HTTP handshake secara detail menggunakan `curl`.

### Tugas

```bash
# A. Verbose GET request — lihat SEMUA header
curl -v https://httpbin.org/get 2>&1

# Perhatikan:
# * garis dengan ">" = REQUEST header (yang kamu kirim)
# * garis dengan "<" = RESPONSE header (yang server balas)
# * TLS handshake details
```

```bash
# B. Hanya tampilkan response headers
curl -I https://httpbin.org/get

# C. POST request dengan JSON body
curl -X POST https://httpbin.org/post \
  -H "Content-Type: application/json" \
  -d '{"name": "devops-student", "skill": "linux"}'

# D. Download file dan tampilkan progress
curl -o /tmp/test-download.html -w "\n--- Stats ---\nHTTP Code: %{http_code}\nTotal Time: %{time_total}s\nDownload Speed: %{speed_download} bytes/s\nSize: %{size_download} bytes\n" https://httpbin.org/html

# E. Follow redirects
curl -L -v http://github.com 2>&1 | grep -E "^(<|>) (HTTP|Location|Host)"

# F. Test berbagai status code
curl -w "%{http_code}" -o /dev/null -s https://httpbin.org/status/200
curl -w "%{http_code}" -o /dev/null -s https://httpbin.org/status/404
curl -w "%{http_code}" -o /dev/null -s https://httpbin.org/status/500
```

### Deliverable

Buat file `~/devops-lab/docs/http-headers.md`:

```markdown
# HTTP Headers Cheat Sheet

## Request Headers Penting
| Header | Fungsi | Contoh |
|--------|--------|--------|
| Host | ... | `Host: httpbin.org` |
| User-Agent | ... | ... |
| Accept | ... | ... |
| Content-Type | ... | ... |
| Authorization | ... | ... |

## Response Headers Penting
| Header | Fungsi | Contoh |
|--------|--------|--------|
| Content-Type | ... | ... |
| Content-Length | ... | ... |
| Set-Cookie | ... | ... |
| Cache-Control | ... | ... |
| X-Request-Id | ... | ... |

## Status Code Categories
| Range | Arti | Contoh |
|-------|------|--------|
| 2xx | ... | 200 OK, 201 Created |
| 3xx | ... | 301, 302 |
| 4xx | ... | 400, 401, 403, 404 |
| 5xx | ... | 500, 502, 503 |
```

### Kriteria Selesai

- [ ] Bisa menjalankan `curl` verbose dan membaca output
- [ ] Paham perbedaan GET, POST, PUT, DELETE
- [ ] File `http-headers.md` lengkap

---

## Latihan 2.3 — Port, Proses & Local DNS

### Deskripsi

Identifikasi port yang listening, kelola service, dan setup custom domain lokal.

### Tugas — Port & Proses

```bash
# A. Lihat semua port yang listening
sudo ss -tulnp
# t = TCP, u = UDP, l = listening, n = numeric, p = process

# Catat dan jelaskan setiap baris output:
# - Port berapa?
# - Proses apa?
# - Untuk apa?

# B. Alternatif: netstat
sudo netstat -tulnp

# C. Cek apakah port tertentu sedang dipakai
sudo ss -tulnp | grep ":80"
sudo ss -tulnp | grep ":22"

# D. Lihat proses mana yang pakai port tertentu
sudo lsof -i :80
```

### Tugas — Install & Test Nginx

```bash
# A. Install nginx
sudo apt install nginx -y

# B. Start nginx
sudo service nginx start

# C. Cek port 80 listening
sudo ss -tulnp | grep ":80"

# D. Akses dari terminal
curl http://localhost

# E. Akses dari browser Windows: buka http://localhost

# F. Edit halaman default
sudo nano /var/www/html/index.html
# Ubah isi menjadi: <h1>Hello from WSL DevOps Lab!</h1>

# G. Reload nginx
sudo service nginx reload

# H. Cek lagi dari browser — halaman harus berubah

# I. Stop nginx
sudo service nginx stop

# J. Pastikan port 80 sudah tidak listening
sudo ss -tulnp | grep ":80"
# Seharusnya tidak ada output
```

### Tugas — Local DNS via /etc/hosts

```bash
# A. Tambahkan custom domain
sudo tee -a /etc/hosts << 'EOF'
127.0.0.1   myapp.local
127.0.0.1   api.local
127.0.0.1   dashboard.local
EOF

# B. Start nginx lagi
sudo service nginx start

# C. Test resolve
ping -c 2 myapp.local
curl http://myapp.local
curl http://api.local
curl http://dashboard.local
# Semua harus menampilkan halaman Nginx yang sama

# D. Buktikan DNS lokal bekerja
getent hosts myapp.local
```

### Deliverable

Buat file `~/devops-lab/docs/port-inventory.md`:

```markdown
# Port Inventory — My WSL

| Port | Protocol | Proses | Fungsi |
|------|----------|--------|--------|
| 22   | TCP      | sshd   | SSH remote access |
| 80   | TCP      | nginx  | Web server HTTP |
| ...  | ...      | ...    | ... |

## Custom Local DNS
| Domain | IP | Kegunaan |
|--------|-----|----------|
| myapp.local | 127.0.0.1 | ... |
| api.local | 127.0.0.1 | ... |
```

### Kriteria Selesai

- [ ] Bisa membaca output `ss -tulnp` dan menjelaskan setiap entry
- [ ] Nginx berhasil diinstall, diakses, diedit, dan di-stop
- [ ] 3 custom domain di `/etc/hosts` bisa di-resolve dan diakses
- [ ] File `port-inventory.md` lengkap

---

## Latihan 2.4 — Network Troubleshooting

### Deskripsi

Latihan diagnosa masalah jaringan menggunakan berbagai tools.

### Tugas

```bash
# A. Ping — cek konektivitas
ping -c 5 google.com
ping -c 5 8.8.8.8
# Bandingkan: apakah ping by domain vs IP berbeda latensinya?

# B. Traceroute — lihat jalur paket
traceroute google.com
# Jika traceroute belum ada: sudo apt install traceroute -y

# C. Cek IP address WSL kamu
ip addr show eth0
hostname -I

# D. Cek default gateway
ip route show default

# E. Cek koneksi ke port tertentu (tanpa telnet)
# Port terbuka:
timeout 3 bash -c '</dev/tcp/google.com/443 && echo "OPEN" || echo "CLOSED"'
# Port tertutup:
timeout 3 bash -c '</dev/tcp/google.com/12345 && echo "OPEN" || echo "CLOSED"'

# F. wget — download file dan cek speed
wget --spider https://releases.ubuntu.com/24.04/ubuntu-24.04-desktop-amd64.iso
# --spider = hanya cek, tidak download

# G. Cek public IP kamu
curl -s https://ifconfig.me
curl -s https://ipinfo.io/json | python3 -m json.tool
```

### Tantangan Troubleshooting

Simulasikan dan perbaiki 3 masalah ini:

```bash
# Masalah 1: DNS tidak bisa resolve
# Simulasi: ganti nameserver ke IP yang salah
sudo cp /etc/resolv.conf /etc/resolv.conf.bak
echo "nameserver 1.2.3.4" | sudo tee /etc/resolv.conf
# Test: curl google.com — pasti gagal
# Fix: kembalikan resolv.conf
sudo cp /etc/resolv.conf.bak /etc/resolv.conf

# Masalah 2: Port sudah dipakai
# Start nginx, lalu coba start service lain di port 80
# Bagaimana cara identifikasi siapa yang pakai port 80?

# Masalah 3: Tidak bisa akses website tertentu
# Bagaimana langkah diagnosa? Tulis stepnya:
# 1. ping domain → cek DNS dan konektivitas
# 2. dig domain → cek DNS resolution
# 3. curl -v domain → cek HTTP level
# 4. traceroute domain → cek routing
```

### Kriteria Selesai

- [ ] Semua network tools (ping, traceroute, dig, curl, ss, ip) bisa digunakan
- [ ] Bisa mendiagnosa 3 masalah troubleshooting di atas
- [ ] Paham perbedaan DNS issue vs routing issue vs port issue

---

## Checklist Akhir Modul 2

- [ ] Paham model OSI/TCP-IP minimal layer 3, 4, 7
- [ ] Bisa melakukan DNS lookup dan membaca hasilnya
- [ ] Bisa inspect HTTP request/response dengan `curl -v`
- [ ] Bisa identifikasi port listening dan proses yang memakainya
- [ ] Bisa setup local DNS via `/etc/hosts`
- [ ] Semua dokumentasi di `~/devops-lab/docs/` dan di-push ke GitHub
