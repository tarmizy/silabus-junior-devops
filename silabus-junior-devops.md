# Silabus Junior DevOps Engineer — Homelab Edition

> **Referensi:** [roadmap.sh/devops](https://roadmap.sh/devops)
> **Environment:** 1 PC + WSL2 Ubuntu (semua praktik di lokal, tanpa cloud)
> **Durasi:** ~18 Minggu (~4.5 Bulan)
> **Level:** Pemula → Junior DevOps Engineer

---

## Cara Menggunakan Silabus Ini

- Semua tugas dikerjakan di **WSL2 Ubuntu** pada 1 PC, tanpa butuh akun cloud.
- Tandai `[ ]` menjadi `[x]` setelah selesai.
- Fokus **hands-on** — minimal teori, maksimal praktik terminal.
- Tools yang butuh "banyak server" disimulasikan pakai Docker container.

---

## Phase 1: Fondasi (Minggu 1–6)

### Modul 1 — Linux & Command Line (Minggu 1–2)

**Tujuan:** Nyaman navigasi dan administrasi Linux via terminal.

| # | Topik | Deskripsi |
|---|-------|-----------|
| 1 | Navigasi filesystem | `cd`, `ls`, `pwd`, `mkdir`, `rm`, `cp`, `mv`, `find`, `locate` |
| 2 | File permissions | `chmod`, `chown`, `chgrp`, umask, sticky bit |
| 3 | Text processing | `cat`, `less`, `head`, `tail`, `grep`, `sed`, `awk`, `cut`, `sort`, `uniq`, `wc` |
| 4 | I/O redirection & pipes | `>`, `>>`, `<`, `|`, `tee`, `xargs` |
| 5 | Process management | `ps`, `top`, `htop`, `kill`, `bg`, `fg`, `nohup`, `systemctl` |
| 6 | Package management | `apt update`, `apt install`, `apt remove`, `dpkg`, `snap` |
| 7 | Archiving & compression | `tar`, `gzip`, `zip`, `unzip` |
| 8 | User & group management | `useradd`, `usermod`, `passwd`, `/etc/passwd`, `/etc/shadow` |
| 9 | Cron & scheduling | `crontab -e`, format waktu cron, `at` |
| 10 | Disk & storage | `df`, `du`, `lsblk`, `mount`, `fdisk` dasar |

**Tugas Praktik:**

- [ ] **T1.1** — Buat struktur folder: `~/devops-lab/{scripts,configs,logs,backup}`. Generate 20 file `.log` dummy (isi random via `/dev/urandom | base64`). Gunakan satu pipeline command untuk menghitung total baris semua file `.log` dan menampilkan 3 file terbesar.
- [ ] **T1.2** — Buat user `devops-student`, tambahkan ke group `sudo`. Login sebagai user tersebut (`su - devops-student`), buat file, lalu ubah ownership-nya ke user utamamu. Dokumentasikan perbedaan `chmod 755` vs `chmod 644`.
- [ ] **T1.3** — Download sample log (atau gunakan `/var/log/syslog`). Gunakan kombinasi `grep | awk | sort | uniq -c | sort -rn | head` untuk mengekstrak 10 kata/pattern paling sering muncul. Simpan hasilnya ke file `report.txt`.
- [ ] **T1.4** — Buat script `cleanup.sh` yang menghapus file `.log` lebih dari 7 hari di `~/devops-lab/logs/`. Daftarkan di `crontab` agar jalan setiap hari jam 2 pagi. Buktikan cron berjalan dari `/var/log/syslog` atau output log.

---

### Modul 2 — Networking Fundamentals (Minggu 3)

**Tujuan:** Paham dasar jaringan untuk troubleshooting.

| # | Topik | Deskripsi |
|---|-------|-----------|
| 1 | Model OSI & TCP/IP | Layer-layer dan fungsinya |
| 2 | DNS | Cara resolusi domain, `/etc/hosts`, `/etc/resolv.conf`, `dig`, `nslookup` |
| 3 | HTTP/HTTPS | Request/response, status code, header |
| 4 | Ports & protocols | Common ports (22, 80, 443, 3306, 5432, 6379, 8080), TCP vs UDP |
| 5 | Network tools | `ping`, `traceroute`, `curl`, `wget`, `netstat`, `ss`, `ip addr` |
| 6 | Firewall dasar | `ufw` allow/deny, iptables overview |
| 7 | Local DNS | Edit `/etc/hosts` untuk custom domain lokal |

**Tugas Praktik:**

- [ ] **T2.1** — Gunakan `dig` dan `nslookup` untuk trace DNS dari 5 domain. Catat IP, CNAME, TTL, name server. Tulis ke `dns-report.md`.
- [ ] **T2.2** — Gunakan `curl -v` ke `https://httpbin.org/get`. Catat setiap header request/response dan jelaskan fungsinya.
- [ ] **T2.3** — Gunakan `ss -tulnp` untuk list semua port listening. Identifikasi setiap proses. Tambahkan 3 entry custom di `/etc/hosts` (misal `myapp.local`, `db.local`, `cache.local` pointing ke `127.0.0.1`). Buktikan `curl http://myapp.local` bisa resolve.
- [ ] **T2.4** — Install `nginx` di WSL. Akses dari browser Windows via `http://localhost`. Edit halaman default. Stop nginx, cek port sudah tidak listening lagi dengan `ss`.

---

### Modul 3 — Version Control: Git (Minggu 4)

**Tujuan:** Menguasai Git workflow untuk kerja tim.

| # | Topik | Deskripsi |
|---|-------|-----------|
| 1 | Git basics | `init`, `clone`, `add`, `commit`, `status`, `log`, `diff` |
| 2 | Branching & merging | `branch`, `checkout`, `switch`, `merge`, `rebase`, conflict resolution |
| 3 | Remote repository | `remote`, `push`, `pull`, `fetch`, GitHub |
| 4 | Git workflow | GitFlow, trunk-based development |
| 5 | Advanced Git | `stash`, `cherry-pick`, `reset`, `revert`, `.gitignore`, hooks |
| 6 | Conventional commits | Format commit message standar |

**Tugas Praktik:**

- [ ] **T3.1** — Buat repo GitHub `devops-lab`. Buat branch `feature/add-readme`, tambahkan `README.md` berisi deskripsi project. Push, buat Pull Request, review sendiri, lalu merge.
- [ ] **T3.2** — Simulasikan merge conflict: buat 2 branch yang edit baris yang sama. Resolve manual, commit, dan dokumentasikan prosesnya di `git-conflict-notes.md`.
- [ ] **T3.3** — Buat `.gitignore` lengkap: `*.log`, `node_modules/`, `.env`, `*.pyc`, `__pycache__/`, `*.tar.gz`. Push ke repo.
- [ ] **T3.4** — Buat Git hook `pre-commit` yang mengecek apakah ada string `PASSWORD=` atau `SECRET=` di file yang di-stage. Jika ada, tolak commit dan tampilkan warning.

---

### Modul 4 — Scripting: Bash & Python (Minggu 5–6)

**Tujuan:** Otomasi tugas repetitif dengan scripting.

**Bash:**

| # | Topik | Deskripsi |
|---|-------|-----------|
| 1 | Variables & arrays | Deklarasi, string manipulation |
| 2 | Conditionals | `if/elif/else`, `[[ ]]`, file test (`-f`, `-d`, `-e`) |
| 3 | Loops | `for`, `while`, `until`, loop over files |
| 4 | Functions | Parameter, return, local variables |
| 5 | Error handling | `set -euo pipefail`, `trap`, exit codes |
| 6 | Practical patterns | Menu interaktif, progress bar, argument parsing (`getopts`) |

**Python:**

| # | Topik | Deskripsi |
|---|-------|-----------|
| 1 | Syntax dasar | Variables, f-string, list/dict comprehension |
| 2 | File I/O | Baca/tulis file, CSV, JSON, YAML |
| 3 | DevOps libraries | `os`, `subprocess`, `shutil`, `requests`, `json`, `yaml` |
| 4 | Error handling | `try/except/finally`, custom exceptions |
| 5 | CLI tools | `argparse`, `sys.argv`, exit codes |

**Tugas Praktik:**

- [ ] **T4.1 (Bash)** — Buat `server-stats.sh` yang menampilkan: CPU usage (dari `/proc/stat` atau `top -bn1`), memory usage (`free -m`), disk usage (`df -h`), top 5 proses by memory, uptime, dan jumlah user login. Output formatted rapi dengan warna (ANSI escape codes).
- [ ] **T4.2 (Bash)** — Buat `backup.sh` yang: (1) terima parameter folder sumber, (2) compress ke `.tar.gz` dengan timestamp, (3) simpan di `~/backups/`, (4) hapus backup lebih dari 5 file (retain 5 terbaru), (5) tulis log ke `backup.log` dengan timestamp.
- [ ] **T4.3 (Python)** — Buat `health-check.py` yang membaca list URL dari `urls.txt`, cek response (status code + response time), dan output tabel ASCII rapi. Jika ada URL yang down, append ke `alerts.log`.
- [ ] **T4.4 (Python)** — Buat `log-parser.py` yang membaca sample Nginx access log dan menghasilkan: top 10 IP, top 10 URL, distribusi status code (2xx/3xx/4xx/5xx), request per jam. Output ke terminal + simpan summary ke JSON.

---

## Phase 2: Core DevOps Tools (Minggu 7–13)

### Modul 5 — Docker & Containerization (Minggu 7–9)

**Tujuan:** Containerize dan orkestrasi aplikasi di lokal.

| # | Topik | Deskripsi |
|---|-------|-----------|
| 1 | Container concepts | Container vs VM, image vs container, layer, OCI |
| 2 | Docker basics | `run`, `ps`, `images`, `pull`, `exec`, `logs`, `stop`, `rm`, `inspect` |
| 3 | Dockerfile | `FROM`, `RUN`, `COPY`, `ADD`, `WORKDIR`, `EXPOSE`, `CMD`, `ENTRYPOINT` |
| 4 | Multi-stage build | Minimize image size, separate build vs runtime |
| 5 | Volumes & bind mount | Persistent data, `docker volume`, bind mount |
| 6 | Docker networking | Bridge, host, custom network, container DNS |
| 7 | Docker Compose | `docker-compose.yml`, services, depends_on, healthcheck |
| 8 | Image optimization | `.dockerignore`, alpine/slim base, layer ordering |
| 9 | Docker registry | Docker Hub, tag, push, pull |

**Tugas Praktik:**

- [ ] **T5.1** — Tulis Dockerfile untuk app Node.js Express ("Hello World"). Buat 2 versi: biasa dan multi-stage. Bandingkan ukuran image. Push versi kecil ke Docker Hub.
- [ ] **T5.2** — Buat `docker-compose.yml` full stack lokal: Nginx (reverse proxy) → App (Node.js atau Python Flask) → PostgreSQL → Redis. Data DB persistent via named volume. Akses app dari browser via `http://localhost`.
- [ ] **T5.3** — Bandingkan ukuran image Python app dengan base `python:3.12` vs `python:3.12-slim` vs `python:3.12-alpine`. Catat hasilnya di `image-comparison.md`.
- [ ] **T5.4** — Buat custom bridge network `devops-net`. Jalankan 2 container di network tersebut. Buktikan bisa `ping` dan `curl` antar container via nama container.
- [ ] **T5.5** — Buat script `docker-cleanup.sh` yang menghapus: dangling images, stopped containers, unused volumes, dan unused networks. Tampilkan space yang dihemat.

---

### Modul 6 — CI/CD Pipeline (Minggu 10–11)

**Tujuan:** Bangun pipeline otomatis dari commit sampai deploy.

| # | Topik | Deskripsi |
|---|-------|-----------|
| 1 | CI/CD concepts | Continuous Integration, Delivery, Deployment |
| 2 | GitHub Actions | Workflow YAML, jobs, steps, triggers, matrix |
| 3 | Pipeline stages | Lint → Test → Build → Scan → Deploy |
| 4 | Secrets & env | GitHub Secrets, environment variables |
| 5 | Artifacts & caching | Cache dependencies, upload/download artifacts |
| 6 | Self-hosted runner | Jalankan runner di WSL sendiri (opsional) |

**Tugas Praktik:**

- [ ] **T6.1** — Buat GitHub Actions workflow untuk app Node.js: `npm install` → `npm test` → `npm run lint`. Trigger pada push ke `main` dan PR ke `main`.
- [ ] **T6.2** — Tambahkan stage Docker: build image → push ke Docker Hub. Gunakan GitHub Secrets untuk Docker Hub credentials. Tag image dengan commit SHA.
- [ ] **T6.3** — Buat pipeline multi-job: Job 1 (test), Job 2 (build, needs: test), Job 3 (deploy ke container lokal — simulasikan dengan SSH ke localhost atau docker compose up). Gunakan `if: github.ref == 'refs/heads/main'` untuk conditional deploy.
- [ ] **T6.4** — Tambahkan security scan: jalankan `trivy image` pada image yang baru di-build. Jika ada vulnerability CRITICAL, fail pipeline. Output hasil scan sebagai artifact.
- [ ] **T6.5** — (Opsional) Setup GitHub Actions self-hosted runner di WSL. Buat workflow yang jalan di runner lokal dan melakukan `docker compose up -d` setelah build berhasil.

---

### Modul 7 — Configuration Management: Ansible (Minggu 12–13)

**Tujuan:** Otomasi konfigurasi server secara konsisten dan repeatable.

| # | Topik | Deskripsi |
|---|-------|-----------|
| 1 | Ansible concepts | Agentless, push-based, idempotent, YAML |
| 2 | Inventory | Static inventory file, localhost, groups, variables |
| 3 | Ad-hoc commands | `ansible localhost -m ping`, module `-m apt`, `-m copy` |
| 4 | Playbooks | Tasks, handlers, variables, conditionals (`when`), loops |
| 5 | Templates | Jinja2 templates untuk generate config file |
| 6 | Roles | Struktur role, reusable automation |
| 7 | Ansible Vault | Encrypt data sensitif |
| 8 | Ansible + Docker | Manage container via Ansible (module `community.docker`) |

> **Catatan WSL:** Karena hanya punya 1 mesin, semua target menggunakan `localhost` dengan `connection: local`. Untuk simulasi multi-host, gunakan Docker container sebagai target (SSH ke container).

**Tugas Praktik:**

- [ ] **T7.1** — Install Ansible di WSL. Buat inventory file dengan `localhost`. Jalankan ad-hoc: cek disk space (`shell` module), install package `tree` dan `jq` (`apt` module). Jalankan ulang, buktikan idempotent.
- [ ] **T7.2** — Buat playbook `setup-dev.yml` yang install semua dev tools: git, curl, wget, vim, htop, tree, jq, python3-pip, nodejs, docker.io. Jalankan 2x, pastikan run ke-2 menunjukkan `changed=0`.
- [ ] **T7.3** — Buat Ansible role `webserver` dengan struktur lengkap (`tasks/`, `handlers/`, `templates/`, `defaults/`). Role ini: install Nginx, deploy custom `nginx.conf` dari Jinja2 template (port dan server_name dari variabel), restart Nginx via handler.
- [ ] **T7.4** — Buat 2 Docker container (Ubuntu berbasis SSH). Tambahkan ke inventory sebagai group `[webservers]`. Jalankan playbook yang install Nginx ke kedua container sekaligus.
- [ ] **T7.5** — Gunakan `ansible-vault` untuk encrypt file berisi password. Buat playbook yang menggunakan vault tersebut untuk generate file `.env` aplikasi dari template Jinja2.

---

## Phase 3: Orchestration & Observability (Minggu 14–18)

### Modul 8 — Kubernetes Lokal (Minggu 14–16)

**Tujuan:** Orkestrasi container di cluster lokal (minikube/kind).

| # | Topik | Deskripsi |
|---|-------|-----------|
| 1 | K8s concepts | Pod, Node, Cluster, Control Plane, kubelet, etcd |
| 2 | Setup lokal | Minikube atau kind di WSL |
| 3 | kubectl | `get`, `describe`, `logs`, `exec`, `apply`, `delete`, `scale` |
| 4 | Workloads | Pod, Deployment, ReplicaSet |
| 5 | Services | ClusterIP, NodePort, LoadBalancer (via minikube tunnel) |
| 6 | Config & secrets | ConfigMap, Secret, mount sebagai env atau volume |
| 7 | Storage | PersistentVolume (PV), PersistentVolumeClaim (PVC), hostPath |
| 8 | Ingress | Nginx Ingress Controller, routing by path/host |
| 9 | Jobs | Job (one-time), CronJob (scheduled) |
| 10 | Helm | Chart, values.yaml, install, upgrade, rollback |

**Tugas Praktik:**

- [ ] **T8.1** — Install `minikube` + `kubectl` di WSL. Start cluster. Deploy Nginx via `kubectl create deployment`. Expose via `NodePort`. Akses dari browser Windows.
- [ ] **T8.2** — Tulis manifest YAML dari nol: Deployment (3 replicas, resource limits) + Service (ClusterIP) + ConfigMap (berisi config app) + Secret (berisi DB password). Deploy app yang membaca config dari ConfigMap dan secret dari Secret.
- [ ] **T8.3** — Enable Ingress addon di minikube. Buat 2 Deployment (app-a dan app-b). Buat Ingress resource yang routing: `myapp.local/a` → app-a, `myapp.local/b` → app-b. Tambahkan `myapp.local` ke `/etc/hosts`. Buktikan routing bekerja.
- [ ] **T8.4** — Deploy WordPress + MySQL menggunakan Helm chart official. Override values: replica count, resource limits, persistent storage. Lakukan `helm upgrade` (ubah config) dan `helm rollback`.
- [ ] **T8.5** — Buat CronJob K8s yang menjalankan script backup setiap 5 menit (untuk testing). Output disimpan ke PVC. Cek log dengan `kubectl logs`.
- [ ] **T8.6** — Simulasikan failure: delete 1 pod dari Deployment 3 replicas. Amati K8s otomatis membuat pod pengganti. Catat waktu recovery. Lakukan rolling update (ganti image version) dan rollback.

---

### Modul 9 — Monitoring & Logging (Minggu 17–18)

**Tujuan:** Monitor sistem dan diagnosa masalah dari metrics dan log.

| # | Topik | Deskripsi |
|---|-------|-----------|
| 1 | Observability concepts | Metrics, logs, traces — 3 pilar |
| 2 | Prometheus | Scraping, PromQL dasar, exporters |
| 3 | node_exporter | Metrics CPU, memory, disk, network dari host |
| 4 | cAdvisor | Metrics per container |
| 5 | Grafana | Dashboard, panel, datasource, alerting |
| 6 | Loki + Promtail | Log aggregation, LogQL dasar |
| 7 | Alerting | Grafana alerts, notification channel (webhook) |

**Tugas Praktik:**

- [ ] **T9.1** — Deploy stack monitoring via Docker Compose: Prometheus + node_exporter + Grafana. Buat dashboard Grafana dengan 4 panel: CPU usage, Memory usage, Disk I/O, Network traffic. Semua data dari node_exporter.
- [ ] **T9.2** — Tambahkan cAdvisor ke Compose stack. Buat dashboard baru di Grafana khusus container monitoring: CPU per container, memory per container, network per container.
- [ ] **T9.3** — Setup alerting di Grafana: notifikasi via webhook (gunakan `webhook.site` gratis) jika memory usage > 80% selama 2 menit. Trigger alert dengan stress test (`stress-ng` atau `dd`).
- [ ] **T9.4** — Tambahkan Loki + Promtail ke Compose stack. Konfigurasi Promtail untuk collect log dari semua container. Buat dashboard Grafana yang menampilkan log stream dan filter by container name.
- [ ] **T9.5** — Buat PromQL query untuk: (1) rata-rata CPU 5 menit terakhir, (2) top 3 container by memory, (3) rate request per detik (jika ada app web). Simpan query di `promql-cheatsheet.md`.

---

## Phase 4: Security & Capstone (Minggu 18–18+)

### Modul 10 — Security Basics (Minggu 18)

**Tujuan:** Prinsip keamanan dasar untuk infrastruktur dan pipeline.

| # | Topik | Deskripsi |
|---|-------|-----------|
| 1 | SSH hardening | Key-based auth, disable password login, `~/.ssh/config` |
| 2 | Secrets management | Jangan hardcode — `.env`, Docker secrets, K8s secrets |
| 3 | Image scanning | Trivy untuk scan vulnerability Docker image |
| 4 | File permissions | Principle of least privilege di Linux |
| 5 | Container security | Non-root user di Dockerfile, read-only filesystem, drop capabilities |
| 6 | RBAC Kubernetes | Role, RoleBinding, ServiceAccount |

**Tugas Praktik:**

- [ ] **T10.1** — Generate SSH keypair (`ed25519`). Buat `~/.ssh/config` dengan 3 alias host. Setup SSH ke Docker container (Ubuntu + openssh-server). Login tanpa password.
- [ ] **T10.2** — Scan 5 Docker image populer (`nginx`, `node`, `python`, `postgres`, `redis`) menggunakan `trivy image`. Buat laporan `security-scan.md`: nama image, total CVE per severity (CRITICAL/HIGH/MEDIUM/LOW).
- [ ] **T10.3** — Refactor salah satu Dockerfile yang sudah dibuat: jalankan app sebagai non-root user, gunakan `COPY --chown`, set `USER`, dan tambahkan `HEALTHCHECK`. Bandingkan hasil scan trivy sebelum dan sesudah.
- [ ] **T10.4** — Di minikube: buat namespace `staging`, buat ServiceAccount `deploy-bot`, buat Role yang hanya boleh `get`, `list`, `create`, `update` pada resource `deployments` dan `services`. Bind role ke ServiceAccount. Buktikan ServiceAccount tidak bisa delete atau akses namespace lain.

---

### Modul 11 — Capstone Project

**Tujuan:** Gabungkan semua skill dalam satu project end-to-end di homelab.

**Project: Full DevOps Pipeline — Lokal**

Pilih stack aplikasi (atau pakai app sendiri):

- **Option A:** Node.js (Express) + PostgreSQL + Redis
- **Option B:** Python (FastAPI/Flask) + PostgreSQL + Redis

**Checklist:**

- [ ] **Source Control** — Repo GitHub, branching strategy (main + feature branches), conventional commits, `.gitignore` lengkap.
- [ ] **Scripting** — Minimal 2 script otomasi (backup, health-check, cleanup, atau deploy script).
- [ ] **Containerization** — Multi-stage Dockerfile (image < 150MB). `docker-compose.yml` untuk local development (app + DB + cache + reverse proxy).
- [ ] **CI/CD** — GitHub Actions pipeline: lint → test → build image → scan (trivy) → push Docker Hub. Conditional deploy on `main`.
- [ ] **Configuration Management** — Ansible playbook yang bisa setup fresh Ubuntu (install dependencies, deploy app via Docker Compose, configure Nginx).
- [ ] **Orchestration** — Deploy ke minikube: Deployment + Service + Ingress + ConfigMap + Secret. Helm chart opsional tapi nilai plus.
- [ ] **Monitoring** — Prometheus + Grafana dashboard (minimal 4 panel: CPU, Memory, HTTP requests, error rate). Alert minimal 1 rule.
- [ ] **Logging** — Loki + Promtail, log dari semua container visible di Grafana.
- [ ] **Security** — Image scan di CI, non-root container, secrets tidak hardcoded, SSH key-based.
- [ ] **Dokumentasi** — `README.md` lengkap: arsitektur diagram (bisa ASCII art), cara setup dari nol, cara deploy, troubleshooting umum.

---

## Tools Summary

| Kategori | Tools |
|----------|-------|
| OS | Ubuntu di WSL2 |
| Version Control | Git, GitHub |
| Scripting | Bash, Python 3 |
| Container | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Config Management | Ansible |
| Orchestration | Kubernetes (minikube), Helm |
| Monitoring | Prometheus, Grafana, node_exporter, cAdvisor |
| Logging | Loki, Promtail |
| Security | Trivy, SSH, UFW |

---

## Referensi Belajar Gratis

| Topik | Sumber |
|-------|--------|
| Linux | [linuxjourney.com](https://linuxjourney.com), [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) |
| Git | [learngitbranching.js.org](https://learngitbranching.js.org) |
| Docker | [docs.docker.com/get-started](https://docs.docker.com/get-started/) |
| Kubernetes | [kubernetes.io/docs/tutorials](https://kubernetes.io/docs/tutorials/) |
| Ansible | [docs.ansible.com](https://docs.ansible.com/ansible/latest/getting_started/) |
| Prometheus | [prometheus.io/docs](https://prometheus.io/docs/introduction/overview/) |
| Grafana | [grafana.com/tutorials](https://grafana.com/tutorials/) |
| DevOps Roadmap | [roadmap.sh/devops](https://roadmap.sh/devops) |
| Project Ideas | [roadmap.sh/devops/projects](https://roadmap.sh/devops/projects) |

---

## Progress Tracker

| Phase | Modul | Minggu | Status |
|-------|-------|--------|--------|
| 1 — Fondasi | Modul 1: Linux & CLI | 1–2 | ⬜ |
| 1 — Fondasi | Modul 2: Networking | 3 | ⬜ |
| 1 — Fondasi | Modul 3: Git | 4 | ⬜ |
| 1 — Fondasi | Modul 4: Scripting | 5–6 | ⬜ |
| 2 — Core Tools | Modul 5: Docker | 7–9 | ⬜ |
| 2 — Core Tools | Modul 6: CI/CD | 10–11 | ⬜ |
| 2 — Core Tools | Modul 7: Ansible | 12–13 | ⬜ |
| 3 — Orchestration | Modul 8: Kubernetes | 14–16 | ⬜ |
| 3 — Observability | Modul 9: Monitoring & Logging | 17–18 | ⬜ |
| 4 — Security | Modul 10: Security | 18 | ⬜ |
| 4 — Capstone | Modul 11: Final Project | 18+ | ⬜ |

---

> **Tips:** Semua yang ada di silabus ini bisa jalan di 1 PC + WSL2. Tidak perlu cloud, tidak perlu VPS. Docker container adalah "server virtual" kamu. Minikube adalah "cluster" kamu. Kalau nanti sudah nyaman, baru ekspansi ke cloud (AWS Free Tier) atau Proxmox homelab.
