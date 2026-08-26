# Modul 4 — Scripting: Bash & Python

> **Durasi:** 2 Minggu | **Environment:** WSL2 Ubuntu
> **Prasyarat:** Modul 1–3 selesai

---

## Objektif

Setelah menyelesaikan modul ini, kamu mampu:

1. Menulis Bash script dengan error handling yang baik
2. Menulis Python script untuk otomasi DevOps
3. Memproses file (CSV, JSON, YAML, log) secara programmatic
4. Membuat CLI tool yang bisa dipakai ulang

---

## Minggu 1 — Bash Scripting

### Latihan 4.1 — Server Stats Script

#### Deskripsi

Buat script yang menampilkan informasi sistem secara lengkap dan rapi.

#### Tugas

Buat file `scripts/server-stats.sh`:

```bash
#!/bin/bash
set -euo pipefail

# ====== WARNA (ANSI escape codes) ======
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
CYAN='\033[0;36m'
NC='\033[0m' # No Color
BOLD='\033[1m'

# ====== FUNGSI ======
print_header() {
  echo -e "${CYAN}============================================${NC}"
  echo -e "${BOLD}  SERVER STATS - $(date '+%Y-%m-%d %H:%M:%S')${NC}"
  echo -e "${CYAN}============================================${NC}"
}

print_section() {
  echo -e "\n${YELLOW}--- $1 ---${NC}"
}

# ====== SYSTEM INFO ======
print_header

print_section "System"
echo -e "  Hostname : ${GREEN}$(hostname)${NC}"
echo -e "  OS       : $(lsb_release -d 2>/dev/null | cut -f2 || cat /etc/os-release | grep PRETTY | cut -d= -f2 | tr -d '"')"
echo -e "  Kernel   : $(uname -r)"
echo -e "  Uptime   : $(uptime -p)"

# ====== CPU ======
print_section "CPU"
# TODO: Kamu lengkapi bagian ini
# Tampilkan:
# - CPU model (dari /proc/cpuinfo)
# - Jumlah core
# - CPU usage % (dari top -bn1 atau /proc/stat)

# ====== MEMORY ======
print_section "Memory"
# TODO: Kamu lengkapi bagian ini
# Tampilkan:
# - Total / Used / Free / Available
# - Percentage used
# - Warna: hijau jika < 70%, kuning 70-90%, merah > 90%

# ====== DISK ======
print_section "Disk"
# TODO: Kamu lengkapi bagian ini
# Tampilkan df -h untuk / dan /home
# Warna: hijau < 70%, kuning 70-90%, merah > 90%

# ====== TOP PROCESSES ======
print_section "Top 5 Processes by Memory"
echo -e "  ${BOLD}PID      MEM%   CPU%   COMMAND${NC}"
# TODO: Gunakan ps aux --sort=-%mem | head -6
# Format output rapi dengan printf atau awk

# ====== NETWORK ======
print_section "Network"
# TODO: Tampilkan IP address (ip -4 addr show | grep inet)
# Tampilkan jumlah koneksi aktif (ss -s)

echo -e "\n${CYAN}============================================${NC}"
```

#### Yang Harus Kamu Kerjakan

1. Lengkapi semua bagian `# TODO`
2. Tambahkan logic warna berdasarkan threshold (hijau/kuning/merah)
3. Script harus bisa jalan tanpa error (`set -euo pipefail`)
4. Tambahkan option `--json` yang output dalam format JSON

```bash
# Contoh penggunaan:
./scripts/server-stats.sh          # Output rapi berwarna
./scripts/server-stats.sh --json   # Output JSON
```

#### Kriteria Selesai

- [ ] Script menampilkan semua section (System, CPU, Memory, Disk, Process, Network)
- [ ] Ada warna berdasarkan threshold
- [ ] `--json` flag menghasilkan valid JSON
- [ ] Script menggunakan `set -euo pipefail`

---

### Latihan 4.2 — Backup Script

#### Deskripsi

Buat script backup yang production-ready dengan logging dan retention.

#### Tugas

Buat file `scripts/backup.sh`:

```bash
#!/bin/bash
set -euo pipefail

# ====== KONFIGURASI ======
BACKUP_DIR="$HOME/backups"
LOG_FILE="$BACKUP_DIR/backup.log"
RETAIN_COUNT=5   # Simpan 5 backup terbaru

# ====== FUNGSI ======
log() {
  local level="$1"
  shift
  echo "[$(date '+%Y-%m-%d %H:%M:%S')] [$level] $*" | tee -a "$LOG_FILE"
}

usage() {
  echo "Usage: $0 <source_directory>"
  echo ""
  echo "Options:"
  echo "  -r, --retain N    Keep N latest backups (default: 5)"
  echo "  -d, --dest DIR    Backup destination (default: ~/backups)"
  echo "  -h, --help        Show this help"
  exit 1
}

# ====== TODO: Kamu implementasikan ======

# 1. Parse arguments (source directory wajib ada)
#    Gunakan while + case untuk parse -r, -d, -h flags

# 2. Validasi: cek apakah source directory ada
#    Jika tidak ada, log ERROR dan exit 1

# 3. Buat backup directory jika belum ada

# 4. Buat archive dengan timestamp
#    Format nama: backup_FOLDERNAME_20260825_143000.tar.gz

# 5. Compress source directory
#    Log: "Starting backup of /path/to/source..."
#    Log: "Backup created: filename (SIZE)"

# 6. Hapus backup lama (retain hanya N terbaru)
#    List semua backup_FOLDERNAME_*.tar.gz
#    Sort by date, hapus yang lebih dari RETAIN_COUNT
#    Log setiap file yang dihapus

# 7. Tampilkan summary
#    - Backup baru: nama file + ukuran
#    - Total backup tersisa
#    - Total disk usage backup dir
```

#### Test

```bash
chmod +x scripts/backup.sh

# Test 1: backup folder scripts
./scripts/backup.sh ~/devops-lab/scripts

# Test 2: backup folder configs
./scripts/backup.sh ~/devops-lab/configs

# Test 3: jalankan 7 kali untuk test retention (harus tersisa 5)
for i in $(seq 1 7); do
  ./scripts/backup.sh ~/devops-lab/scripts
  sleep 1   # biar timestamp beda
done
ls -la ~/backups/backup_scripts_*
# Harus ada tepat 5 file

# Test 4: directory tidak ada (harus error)
./scripts/backup.sh /path/yang/tidak/ada

# Test 5: custom retain count
./scripts/backup.sh -r 3 ~/devops-lab/configs

# Cek log
cat ~/backups/backup.log
```

#### Kriteria Selesai

- [ ] Script menerima source directory sebagai argument
- [ ] Support flags: `-r/--retain`, `-d/--dest`, `-h/--help`
- [ ] Backup berhasil dibuat dengan nama bertimestamp
- [ ] Retention bekerja (simpan N terbaru, hapus sisanya)
- [ ] Setiap aksi tercatat di `backup.log` dengan timestamp

---

## Minggu 2 — Python Scripting

### Latihan 4.3 — Health Check Script

#### Persiapan

```bash
# Install Python dependencies
sudo apt install python3 python3-pip -y
pip3 install requests pyyaml --break-system-packages
```

#### Tugas

Buat file `scripts/health-check.py`:

```python
#!/usr/bin/env python3
"""
Health Check Tool — cek apakah list URL merespon HTTP 200.
Usage: python3 health-check.py [--urls FILE] [--timeout SECONDS]
"""

import argparse
import requests
import time
import json
from datetime import datetime

# ====== KONFIGURASI DEFAULT ======
DEFAULT_URLS_FILE = "urls.txt"
DEFAULT_TIMEOUT = 5

def check_url(url: str, timeout: int) -> dict:
    """
    Cek satu URL, return dict dengan status.

    TODO: Implementasikan fungsi ini
    Return format:
    {
        "url": "https://...",
        "status_code": 200,
        "response_time_ms": 123.45,
        "status": "UP" atau "DOWN",
        "error": None atau "error message"
    }
    """
    pass  # TODO: implementasikan

def print_table(results: list):
    """
    Print hasil dalam format tabel ASCII.

    TODO: Implementasikan fungsi ini
    Output contoh:
    +-------------------------------+--------+----------+--------+
    | URL                           | Status | Code     | Time   |
    +-------------------------------+--------+----------+--------+
    | https://google.com            | UP     | 200      | 45ms   |
    | https://nonexistent.invalid   | DOWN   | -        | -      |
    +-------------------------------+--------+----------+--------+
    """
    pass  # TODO: implementasikan

def save_alerts(results: list, alert_file: str = "alerts.log"):
    """
    Simpan URL yang DOWN ke alert file.

    TODO: Implementasikan
    Format: [2026-08-25 14:30:00] ALERT: https://... is DOWN (error message)
    """
    pass  # TODO: implementasikan

def main():
    # TODO: Implementasikan argparse
    # --urls FILE    : path ke file berisi list URL (default: urls.txt)
    # --timeout N    : timeout per request dalam detik (default: 5)
    # --output json  : output dalam format JSON ke stdout

    # TODO: Baca URL dari file (satu URL per baris, skip baris kosong dan komentar #)

    # TODO: Loop setiap URL, panggil check_url()

    # TODO: Print tabel hasil

    # TODO: Simpan alert untuk yang DOWN

    # TODO: Exit code 1 jika ada yang DOWN, 0 jika semua UP
    pass

if __name__ == "__main__":
    main()
```

#### Buat juga file `urls.txt`:

```
# URLs to monitor
https://google.com
https://github.com
https://httpbin.org/status/200
https://httpbin.org/status/500
https://this-domain-does-not-exist.invalid
https://httpbin.org/delay/10
```

#### Test

```bash
# Basic run
python3 scripts/health-check.py

# Custom urls file
python3 scripts/health-check.py --urls urls.txt

# Custom timeout
python3 scripts/health-check.py --timeout 3

# JSON output
python3 scripts/health-check.py --output json

# Cek alerts log
cat alerts.log

# Cek exit code
python3 scripts/health-check.py
echo $?   # 1 jika ada yang DOWN
```

#### Kriteria Selesai

- [ ] Script membaca URL dari file
- [ ] Output tabel ASCII yang rapi
- [ ] URL yang DOWN disimpan ke `alerts.log`
- [ ] Support `--urls`, `--timeout`, `--output json`
- [ ] Exit code benar (0=semua UP, 1=ada DOWN)

---

### Latihan 4.4 — Nginx Log Parser

#### Persiapan

```bash
# Buat sample Nginx access log
cat > ~/devops-lab/logs/nginx-access.log << 'LOGEOF'
192.168.1.10 - - [25/Aug/2026:08:01:23 +0000] "GET /api/users HTTP/1.1" 200 1234 "-" "Mozilla/5.0"
192.168.1.10 - - [25/Aug/2026:08:02:45 +0000] "GET /api/products HTTP/1.1" 200 5678 "-" "Mozilla/5.0"
10.0.0.5 - - [25/Aug/2026:08:03:01 +0000] "POST /api/login HTTP/1.1" 401 89 "-" "curl/7.68"
192.168.1.20 - - [25/Aug/2026:08:05:12 +0000] "GET /api/users HTTP/1.1" 200 1234 "-" "Mozilla/5.0"
10.0.0.5 - - [25/Aug/2026:08:05:30 +0000] "POST /api/login HTTP/1.1" 401 89 "-" "curl/7.68"
10.0.0.5 - - [25/Aug/2026:08:06:00 +0000] "POST /api/login HTTP/1.1" 200 456 "-" "curl/7.68"
192.168.1.10 - - [25/Aug/2026:08:07:00 +0000] "GET /api/products HTTP/1.1" 500 0 "-" "Mozilla/5.0"
192.168.1.30 - - [25/Aug/2026:08:08:00 +0000] "GET / HTTP/1.1" 200 612 "-" "Mozilla/5.0"
192.168.1.10 - - [25/Aug/2026:08:09:00 +0000] "GET /api/users HTTP/1.1" 200 1234 "-" "Mozilla/5.0"
192.168.1.20 - - [25/Aug/2026:09:01:00 +0000] "GET /api/products HTTP/1.1" 200 5678 "-" "Mozilla/5.0"
10.0.0.5 - - [25/Aug/2026:09:02:00 +0000] "GET /admin HTTP/1.1" 403 162 "-" "curl/7.68"
192.168.1.10 - - [25/Aug/2026:09:03:00 +0000] "DELETE /api/users/5 HTTP/1.1" 403 89 "-" "Mozilla/5.0"
192.168.1.30 - - [25/Aug/2026:09:04:00 +0000] "GET /health HTTP/1.1" 200 2 "-" "kube-probe/1.28"
10.0.0.5 - - [25/Aug/2026:09:05:00 +0000] "POST /api/login HTTP/1.1" 401 89 "-" "curl/7.68"
192.168.1.20 - - [25/Aug/2026:10:01:00 +0000] "GET /api/users HTTP/1.1" 200 1234 "-" "Mozilla/5.0"
192.168.1.10 - - [25/Aug/2026:10:02:00 +0000] "PUT /api/users/3 HTTP/1.1" 200 345 "-" "Mozilla/5.0"
10.0.0.8 - - [25/Aug/2026:10:03:00 +0000] "GET /api/products HTTP/1.1" 200 5678 "-" "python-requests/2.28"
192.168.1.30 - - [25/Aug/2026:10:04:00 +0000] "GET / HTTP/1.1" 200 612 "-" "Mozilla/5.0"
10.0.0.5 - - [25/Aug/2026:10:05:00 +0000] "POST /api/login HTTP/1.1" 401 89 "-" "curl/7.68"
192.168.1.10 - - [25/Aug/2026:11:01:00 +0000] "GET /api/users HTTP/1.1" 200 1234 "-" "Mozilla/5.0"
LOGEOF
```

#### Tugas

Buat file `scripts/log-parser.py`:

```python
#!/usr/bin/env python3
"""
Nginx Access Log Parser
Usage: python3 log-parser.py <logfile> [--top N] [--output json]
"""

import re
import argparse
import json
from collections import Counter, defaultdict

# Regex pattern untuk Nginx combined log format
LOG_PATTERN = re.compile(
    r'(?P<ip>\S+) \S+ \S+ '
    r'\[(?P<datetime>[^\]]+)\] '
    r'"(?P<method>\S+) (?P<url>\S+) \S+" '
    r'(?P<status>\d{3}) (?P<size>\d+) '
    r'"[^"]*" "(?P<user_agent>[^"]*)"'
)

def parse_log(filepath: str) -> list:
    """Parse log file, return list of dicts."""
    # TODO: Implementasikan
    # Baca file baris per baris
    # Match dengan LOG_PATTERN
    # Return list of dict dengan keys: ip, datetime, method, url, status, size, user_agent
    pass

def top_ips(entries: list, n: int = 10) -> list:
    """Return top N IP addresses by request count."""
    # TODO: Implementasikan
    pass

def top_urls(entries: list, n: int = 10) -> list:
    """Return top N URLs by request count."""
    # TODO: Implementasikan
    pass

def status_distribution(entries: list) -> dict:
    """Return dict: {"2xx": count, "3xx": count, "4xx": count, "5xx": count}."""
    # TODO: Implementasikan
    pass

def requests_per_hour(entries: list) -> dict:
    """Return dict: {"08": count, "09": count, ...}."""
    # TODO: Implementasikan
    pass

def print_report(entries: list, top_n: int = 10):
    """
    Print laporan lengkap ke terminal.

    TODO: Implementasikan output seperti ini:

    ============================================
      NGINX LOG ANALYSIS REPORT
      File: nginx-access.log
      Total Requests: 20
    ============================================

    --- Top 10 IP Addresses ---
      1. 192.168.1.10    7 requests  (35.0%)
      2. 10.0.0.5        5 requests  (25.0%)
      ...

    --- Top 10 URLs ---
      1. /api/users      6 requests  (30.0%)
      2. /api/products   4 requests  (20.0%)
      ...

    --- Status Code Distribution ---
      2xx: 14  (70.0%)  ████████████████████
      4xx:  5  (25.0%)  ███████
      5xx:  1  ( 5.0%)  █
      Total: 20

    --- Requests per Hour ---
      08:00  9 requests  █████████
      09:00  5 requests  █████
      10:00  5 requests  █████
      11:00  1 requests  █
    """
    pass

def main():
    # TODO: argparse
    # positional: logfile path
    # --top N: jumlah top entries (default 10)
    # --output json: output JSON ke stdout
    pass

if __name__ == "__main__":
    main()
```

#### Test

```bash
# Basic
python3 scripts/log-parser.py ~/devops-lab/logs/nginx-access.log

# Top 5
python3 scripts/log-parser.py ~/devops-lab/logs/nginx-access.log --top 5

# JSON output
python3 scripts/log-parser.py ~/devops-lab/logs/nginx-access.log --output json

# Simpan JSON report
python3 scripts/log-parser.py ~/devops-lab/logs/nginx-access.log --output json > report.json
python3 -m json.tool report.json   # pretty print untuk verifikasi
```

#### Kriteria Selesai

- [ ] Log file berhasil di-parse (semua baris)
- [ ] Top IPs, Top URLs, Status distribution, Requests/hour — semua benar
- [ ] Output terminal rapi dengan bar chart ASCII
- [ ] `--output json` menghasilkan valid JSON
- [ ] Script handle file not found dengan error message yang jelas

---

### Latihan 4.5 — YAML Config Generator

#### Deskripsi

Buat tool Python yang generate file konfigurasi dari template YAML. Ini pattern yang sangat umum di DevOps.

#### Tugas

Buat file `scripts/config-gen.py`:

```python
#!/usr/bin/env python3
"""
Config Generator — generate config files from YAML template + environment.
Usage: python3 config-gen.py --template template.yaml --env dev --output output/
"""

import yaml
import argparse
import os
from string import Template

# TODO: Implementasikan tool yang:
# 1. Baca file template YAML (berisi placeholder seperti ${DB_HOST}, ${APP_PORT})
# 2. Baca environment-specific values dari file env (dev.yaml, staging.yaml, prod.yaml)
# 3. Replace placeholder dengan values
# 4. Output file konfigurasi final

# Contoh template.yaml:
# app:
#   name: ${APP_NAME}
#   port: ${APP_PORT}
#   debug: ${DEBUG}
# database:
#   host: ${DB_HOST}
#   port: ${DB_PORT}
#   name: ${DB_NAME}

# Contoh dev.yaml:
# APP_NAME: myapp-dev
# APP_PORT: 3000
# DEBUG: true
# DB_HOST: localhost
# DB_PORT: 5432
# DB_NAME: myapp_dev

# Output: config file dengan semua placeholder terisi
```

Buat juga file-file pendukung:

```bash
# Template
cat > configs/template.yaml << 'EOF'
app:
  name: ${APP_NAME}
  port: ${APP_PORT}
  debug: ${DEBUG}
  log_level: ${LOG_LEVEL}

database:
  host: ${DB_HOST}
  port: ${DB_PORT}
  name: ${DB_NAME}
  pool_size: ${DB_POOL_SIZE}

redis:
  host: ${REDIS_HOST}
  port: ${REDIS_PORT}
EOF

# Dev environment
cat > configs/env-dev.yaml << 'EOF'
APP_NAME: myapp-dev
APP_PORT: "3000"
DEBUG: "true"
LOG_LEVEL: debug
DB_HOST: localhost
DB_PORT: "5432"
DB_NAME: myapp_dev
DB_POOL_SIZE: "5"
REDIS_HOST: localhost
REDIS_PORT: "6379"
EOF

# Production environment
cat > configs/env-prod.yaml << 'EOF'
APP_NAME: myapp
APP_PORT: "8080"
DEBUG: "false"
LOG_LEVEL: warn
DB_HOST: db.internal
DB_PORT: "5432"
DB_NAME: myapp_prod
DB_POOL_SIZE: "20"
REDIS_HOST: redis.internal
REDIS_PORT: "6379"
EOF
```

#### Test

```bash
python3 scripts/config-gen.py --template configs/template.yaml --env configs/env-dev.yaml
python3 scripts/config-gen.py --template configs/template.yaml --env configs/env-prod.yaml --output configs/generated/
```

#### Kriteria Selesai

- [ ] Tool membaca template dan env file
- [ ] Semua placeholder ter-replace dengan benar
- [ ] Output file valid YAML
- [ ] Error jelas jika ada placeholder yang tidak punya value

---

## Checklist Akhir Modul 4

- [ ] `server-stats.sh` berjalan dengan output berwarna + opsi JSON
- [ ] `backup.sh` production-ready dengan retention dan logging
- [ ] `health-check.py` bisa monitor list URL dan alert
- [ ] `log-parser.py` menghasilkan report dari Nginx log
- [ ] `config-gen.py` bisa generate config per environment
- [ ] Semua script ada di `~/devops-lab/scripts/` dan di-push ke GitHub
- [ ] Semua script menggunakan error handling yang baik
