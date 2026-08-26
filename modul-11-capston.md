# Modul 11 — Capstone Project

> **Durasi:** 2–3 Minggu | **Environment:** WSL2 Ubuntu (semua lokal)
> **Prasyarat:** Modul 1–10 selesai

---

## Objektif

Menggabungkan **seluruh skill** dari modul 1–10 dalam satu project end-to-end:
Linux, Git, Scripting, Docker, CI/CD, Ansible, Kubernetes, Monitoring, Logging, dan Security.

Project ini menjadi **portfolio utama** kamu saat melamar posisi Junior DevOps.

---

## Pilih Stack Aplikasi

Gunakan salah satu (atau aplikasi yang sedang kamu develop sendiri):

| Option | Stack | Deskripsi |
|--------|-------|-----------|
| A | Node.js (Express) + PostgreSQL + Redis | REST API sederhana (todo/notes/inventory) |
| B | Python (FastAPI) + PostgreSQL + Redis | REST API sederhana |
| C | App kamu sendiri | Pastikan ada endpoint `/health` dan koneksi ke DB |

> Aplikasi **tidak perlu kompleks**. Yang dinilai adalah **infrastruktur dan pipeline**, bukan fitur app.

---

## Struktur Repository

```
capstone-devops/
├── app/                        # Source code aplikasi
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── server.js / main.py
│   ├── package.json / requirements.txt
│   └── tests/
├── docker-compose.yml          # Local development stack
├── docker-compose.prod.yml     # Production-like stack
├── nginx/
│   └── default.conf            # Reverse proxy config
├── ansible/
│   ├── ansible.cfg
│   ├── inventory.ini
│   ├── playbooks/
│   │   └── deploy.yml
│   ├── roles/
│   │   ├── docker-setup/
│   │   └── app-deploy/
│   └── secrets/
│       └── vault.yml           # Encrypted credentials
├── k8s/
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── cronjob-backup.yaml
├── monitoring/
│   ├── docker-compose.monitoring.yml
│   ├── prometheus/
│   │   └── prometheus.yml
│   ├── grafana/
│   │   └── provisioning/
│   ├── promtail/
│   │   └── config.yml
│   └── alerting/
│       └── rules.yml
├── scripts/
│   ├── setup.sh                # One-click local setup
│   ├── health-check.py
│   ├── backup.sh
│   └── docker-cleanup.sh
├── .github/
│   └── workflows/
│       ├── ci.yml              # Test + Lint
│       ├── build.yml           # Docker build + push
│       └── security.yml        # Trivy scan
├── .gitignore
├── .env.example
└── README.md
```

---

## Fase 1 — Aplikasi & Containerization (Hari 1–3)

### 1A. Buat Aplikasi

Buat REST API minimal dengan endpoint berikut:

```
GET  /              → { "app": "capstone-devops", "version": "1.0.0" }
GET  /health        → { "status": "healthy", "db": "connected", "redis": "connected" }
GET  /api/items     → List items dari database
POST /api/items     → Tambah item baru
GET  /api/items/:id → Detail satu item
```

Contoh skeleton Node.js (Express):

```javascript
// app/server.js — kamu kembangkan sendiri
const express = require('express');
const { Pool } = require('pg');
const Redis = require('ioredis');

const app = express();
app.use(express.json());

// TODO: Setup koneksi PostgreSQL (dari env vars)
// TODO: Setup koneksi Redis (dari env vars)
// TODO: Implement endpoints di atas
// TODO: Buat minimal 3 test di tests/

app.listen(process.env.PORT || 3000);
```

Contoh skeleton Python (FastAPI):

```python
# app/main.py — kamu kembangkan sendiri
from fastapi import FastAPI
import asyncpg, aioredis, os

app = FastAPI()

# TODO: Setup koneksi PostgreSQL (dari env vars)
# TODO: Setup koneksi Redis (dari env vars)
# TODO: Implement endpoints di atas
# TODO: Buat minimal 3 test di tests/
```

### Checklist 1A

- [ ] App berjalan lokal (`node server.js` atau `uvicorn main:app`)
- [ ] Endpoint `/health` mengembalikan status DB dan Redis
- [ ] Minimal 3 unit test dan semua passing
- [ ] Environment variables digunakan untuk semua config (tidak hardcoded)

---

### 1B. Dockerfile (Secure & Optimized)

```dockerfile
# app/Dockerfile — kamu tulis sendiri, harus memenuhi:
#
# [ ] Multi-stage build
# [ ] Base image alpine/slim (bukan full)
# [ ] Pin version (misal node:20.x-alpine, BUKAN node:latest)
# [ ] Non-root user (addgroup + adduser)
# [ ] COPY --chown
# [ ] USER directive
# [ ] HEALTHCHECK
# [ ] .dockerignore lengkap
# [ ] Final image < 150MB
```

### Checklist 1B

- [ ] `docker build` sukses
- [ ] Image size < 150MB
- [ ] Container berjalan sebagai non-root (`docker run --rm <image> whoami` → bukan root)
- [ ] `trivy image <image>` — tidak ada CRITICAL vulnerability

---

### 1C. Docker Compose (Local Development)

```yaml
# docker-compose.yml — kamu tulis sendiri, harus ada:
#
# Services:
#   nginx:     reverse proxy → app (port 80)
#   app:       build dari ./app, TIDAK expose port ke host
#   db:        postgres:16-alpine, persistent volume
#   redis:     redis:7-alpine
#
# Requirements:
# [ ] Nginx reverse proxy ke app (upstream)
# [ ] App membaca config dari environment variables
# [ ] DB data persistent (named volume)
# [ ] Healthcheck di setiap service
# [ ] depends_on dengan condition: service_healthy
# [ ] Custom network (frontend + backend)
# [ ] .env.example ada (template environment variables)
```

### Test Compose

```bash
# Copy env template
cp .env.example .env
# Edit .env dengan value lokal

# Start
docker compose up -d

# Verifikasi
docker compose ps                        # semua healthy
curl http://localhost/                    # response dari app via nginx
curl http://localhost/health              # db: connected, redis: connected
curl http://localhost/api/items           # list items
curl -X POST http://localhost/api/items \
  -H "Content-Type: application/json" \
  -d '{"name": "Test Item"}'             # create item

# Test persistence
docker compose down
docker compose up -d
curl http://localhost/api/items           # item masih ada

# Cleanup
docker compose down -v
```

### Checklist 1C

- [ ] `docker compose up -d` → semua service running dan healthy
- [ ] App accessible via `http://localhost` (melalui Nginx)
- [ ] Data PostgreSQL persistent setelah restart
- [ ] `.env.example` ada, `.env` di `.gitignore`

---

## Fase 2 — CI/CD Pipeline (Hari 4–6)

### 2A. GitHub Actions: CI

```yaml
# .github/workflows/ci.yml — kamu tulis sendiri
#
# Trigger: push ke main, PR ke main
#
# Jobs:
#
# lint-and-test:
#   [ ] Checkout
#   [ ] Setup runtime (Node/Python)
#   [ ] Cache dependencies
#   [ ] Install dependencies
#   [ ] Run linter
#   [ ] Run tests
#   [ ] Upload test report sebagai artifact
```

### 2B. GitHub Actions: Build & Push

```yaml
# .github/workflows/build.yml — kamu tulis sendiri
#
# Trigger: push ke main (BUKAN PR)
#
# Jobs:
#
# build-and-push:
#   needs: (import dari ci.yml atau buat dependency)
#   [ ] Checkout
#   [ ] Login Docker Hub (dari GitHub Secrets)
#   [ ] Build image
#   [ ] Tag: latest + commit SHA + date
#   [ ] Push ke Docker Hub
```

### 2C. GitHub Actions: Security Scan

```yaml
# .github/workflows/security.yml — kamu tulis sendiri
#
# Trigger: PR ke main
#
# Jobs:
#
# scan:
#   [ ] Build image
#   [ ] Run trivy scan
#   [ ] Fail jika ada CRITICAL
#   [ ] Upload scan report sebagai artifact
```

### Checklist Fase 2

- [ ] CI pipeline jalan di setiap push dan PR
- [ ] Tests dan linter pass
- [ ] Docker image otomatis di-build dan push ke Docker Hub saat merge ke main
- [ ] Security scan jalan di setiap PR
- [ ] Secrets dikelola via GitHub Secrets

---

## Fase 3 — Configuration Management (Hari 7–8)

### 3A. Ansible Playbook: Deploy

Buat Ansible setup yang bisa deploy app ke fresh server (Docker container sebagai target):

```yaml
# ansible/playbooks/deploy.yml — kamu tulis sendiri
#
# [ ] Install Docker dan Docker Compose pada target
# [ ] Copy docker-compose.prod.yml ke target
# [ ] Copy nginx config ke target
# [ ] Generate .env dari vault secrets (Jinja2 template)
# [ ] Pull latest image dari Docker Hub
# [ ] docker compose up -d
# [ ] Health check setelah deploy
# [ ] Rollback jika health check gagal
```

### 3B. Ansible Vault

```bash
# Buat vault berisi:
# - DB credentials
# - Redis password
# - API keys
# - Docker Hub credentials (untuk pull)

ansible-vault create ansible/secrets/vault.yml
```

### Checklist Fase 3

- [ ] Ansible playbook bisa setup server dari nol
- [ ] Secrets dikelola via Ansible Vault
- [ ] Playbook idempotent (run 2x = `changed=0`)
- [ ] Health check post-deploy

---

## Fase 4 — Kubernetes Deployment (Hari 9–12)

### 4A. Kubernetes Manifests

Tulis semua manifest YAML untuk deploy app ke minikube:

```yaml
# k8s/namespace.yaml
# [ ] Namespace: capstone

# k8s/configmap.yaml
# [ ] APP_ENV, LOG_LEVEL, API_VERSION, dll

# k8s/secret.yaml
# [ ] DB_PASSWORD, REDIS_PASSWORD, API_KEY (base64)

# k8s/deployment.yaml
# [ ] App: 3 replicas, resource limits, probes, envFrom ConfigMap + Secret
# [ ] DB: 1 replica, persistent volume
# [ ] Redis: 1 replica

# k8s/service.yaml
# [ ] app-svc: ClusterIP
# [ ] db-svc: ClusterIP
# [ ] redis-svc: ClusterIP

# k8s/ingress.yaml
# [ ] Host: capstone.local → app-svc

# k8s/cronjob-backup.yaml
# [ ] DB backup setiap hari jam 3 pagi
```

### 4B. Deploy & Test

```bash
# Start minikube
minikube start

# Enable Ingress
minikube addons enable ingress

# Deploy
kubectl apply -f k8s/

# Cek
kubectl get all -n capstone

# Test
echo "$(minikube ip) capstone.local" | sudo tee -a /etc/hosts
curl http://capstone.local/
curl http://capstone.local/health
curl http://capstone.local/api/items

# Test self-healing
kubectl delete pod <app-pod> -n capstone
kubectl get pods -n capstone --watch
# Pod baru harus muncul otomatis

# Test rolling update
kubectl set image deployment/app app=DOCKERHUB/capstone:v2 -n capstone
kubectl rollout status deployment/app -n capstone

# Test rollback
kubectl rollout undo deployment/app -n capstone
```

### Checklist Fase 4

- [ ] Semua manifest YAML ditulis sendiri
- [ ] App berjalan di minikube dengan 3 replicas
- [ ] Ingress routing bekerja (`capstone.local`)
- [ ] ConfigMap dan Secret terbaca
- [ ] CronJob backup terdaftar
- [ ] Rolling update dan rollback berhasil

---

## Fase 5 — Monitoring & Logging (Hari 13–15)

### 5A. Monitoring Stack

```yaml
# monitoring/docker-compose.monitoring.yml
#
# Services:
# [ ] Prometheus (scrape app, node-exporter, cadvisor)
# [ ] Grafana (dashboard + alerting)
# [ ] node-exporter
# [ ] cAdvisor
# [ ] Loki (log aggregation)
# [ ] Promtail (log collector)
```

### 5B. Grafana Dashboard

Buat minimal 2 dashboard:

**Dashboard 1: System & Container Overview**

```
[ ] CPU Usage (host)
[ ] Memory Usage (host)
[ ] Disk Usage
[ ] Network Traffic
[ ] CPU per Container
[ ] Memory per Container
```

**Dashboard 2: Application Metrics**

```
[ ] HTTP request rate (jika app expose metrics, atau gunakan nginx access log)
[ ] Error rate (5xx responses)
[ ] Container restart count
[ ] Active containers
```

### 5C. Alerting

```
[ ] Alert: CPU > 80% selama 5 menit
[ ] Alert: Memory > 85% selama 3 menit
[ ] Alert: Container restart > 3 dalam 10 menit
[ ] Alert: App health endpoint DOWN selama 1 menit
[ ] Contact point: webhook (webhook.site untuk demo)
```

### 5D. Logging

```
[ ] Promtail mengumpulkan log semua container
[ ] Log bisa dilihat di Grafana via Loki
[ ] Bisa filter by container name
[ ] Bisa search log by keyword (error, warning)
```

### Checklist Fase 5

- [ ] Stack monitoring berjalan lengkap
- [ ] 2 dashboard Grafana berfungsi
- [ ] Minimal 4 alert rule terkonfigurasi
- [ ] Centralized logging aktif

---

## Fase 6 — Dokumentasi & Polish (Hari 16–17)

### 6A. README.md

Tulis README yang lengkap dan profesional:

```markdown
# Capstone DevOps Project

## Arsitektur

(gambar diagram ASCII atau link ke gambar)

```
                    ┌──────────┐
    Browser ───────►│  Nginx   │
                    │ (port 80)│
                    └────┬─────┘
                         │
                    ┌────▼─────┐
                    │   App    │
                    │ (Node/Py)│
                    └──┬────┬──┘
                       │    │
                 ┌─────▼┐ ┌▼──────┐
                 │Postgr│ │ Redis  │
                 │  SQL  │ │       │
                 └──────┘ └───────┘
```

## Tech Stack
- ...

## Quick Start (Local Development)

```bash
git clone ...
cp .env.example .env
docker compose up -d
# Akses: http://localhost
```

## Deployment Options

### Option 1: Docker Compose (via Ansible)
```bash
ansible-playbook ansible/playbooks/deploy.yml --ask-vault-pass
```

### Option 2: Kubernetes (Minikube)
```bash
kubectl apply -f k8s/
```

## CI/CD Pipeline
- Push ke main → test → build → scan → push image
- PR ke main → test → security scan

## Monitoring
- Grafana: http://localhost:3000 (admin/devops123)
- Prometheus: http://localhost:9090

## Troubleshooting
- **App tidak start:** cek `docker compose logs app`
- **DB connection error:** pastikan `.env` DB_HOST benar
- **Port 80 sudah dipakai:** `sudo ss -tulnp | grep :80`
- ...
```

### 6B. Architecture Diagram

Buat diagram arsitektur menggunakan ASCII art atau tool gratis (draw.io / excalidraw):

```
Diagram harus menunjukkan:
[ ] Flow request dari user ke app
[ ] Network segmentation (frontend/backend)
[ ] Data persistence (volumes)
[ ] CI/CD pipeline flow
[ ] Monitoring stack
```

### 6C. Scripts Utility

Pastikan script berikut ada dan berfungsi:

```bash
# scripts/setup.sh — One-click setup dari nol
#!/bin/bash
set -euo pipefail
echo "=== Capstone DevOps — Setup ==="

# Cek prerequisites
command -v docker >/dev/null || { echo "Docker not found"; exit 1; }
command -v docker compose >/dev/null || { echo "Docker Compose not found"; exit 1; }

# Setup env
cp -n .env.example .env 2>/dev/null || true

# Start services
docker compose up -d

# Wait for health
echo "Waiting for services..."
sleep 10

# Health check
curl -sf http://localhost/health && echo "✅ App is healthy!" || echo "❌ App is NOT healthy"

echo "=== Setup complete ==="
echo "App: http://localhost"
echo "Grafana: http://localhost:3000"
```

### Checklist Fase 6

- [ ] README.md lengkap (quick start, deployment, monitoring, troubleshooting)
- [ ] Architecture diagram ada
- [ ] `scripts/setup.sh` bisa setup dari nol
- [ ] Semua file committed dan pushed ke GitHub

---

## Rubrik Penilaian

| Komponen | Bobot | Kriteria Lulus |
|----------|-------|----------------|
| **Source Control** | 10% | Branching strategy, conventional commits, clean history |
| **Containerization** | 15% | Multi-stage Dockerfile, optimized image, docker-compose |
| **CI/CD** | 15% | Pipeline berjalan, multi-stage, security scan |
| **Configuration Management** | 10% | Ansible playbook idempotent, vault untuk secrets |
| **Orchestration** | 15% | K8s manifests lengkap, Ingress, rolling update |
| **Monitoring** | 15% | Prometheus + Grafana dashboard, alerting |
| **Logging** | 5% | Centralized logging berfungsi |
| **Security** | 10% | Non-root container, trivy scan, RBAC, secrets management |
| **Dokumentasi** | 5% | README lengkap, diagram, troubleshooting |

**Lulus: ≥ 70% komponen terpenuhi**

---

## Self-Assessment

Sebelum menyatakan capstone selesai, jawab pertanyaan berikut:

```markdown
1. Jika saya `git clone` repo ini di mesin baru dengan Docker,
   bisakah app berjalan hanya dengan `docker compose up -d`?
   [ ] Ya [ ] Tidak → fix

2. Jika saya push commit ke main, apakah pipeline otomatis
   test → build → scan → push image?
   [ ] Ya [ ] Tidak → fix

3. Jika saya delete satu pod di K8s, apakah otomatis diganti?
   [ ] Ya [ ] Tidak → fix

4. Jika CPU spike ke 90%, apakah saya dapat notifikasi?
   [ ] Ya [ ] Tidak → fix

5. Apakah ada SECRET/PASSWORD yang hardcoded di repo?
   [ ] Tidak (aman) [ ] Ya → fix segera!

6. Bisakah orang lain membaca README dan memahami cara
   setup, deploy, dan troubleshoot project ini?
   [ ] Ya [ ] Tidak → perbaiki README
```

---

## Setelah Capstone Selesai

### Portfolio

- [ ] Pin repo `capstone-devops` di GitHub profile
- [ ] Buat GitHub profile README yang menampilkan tech stack dan project ini
- [ ] Export Grafana dashboard sebagai screenshot untuk portfolio

### Dokumentasi Belajar

- [ ] Tulis 1 artikel di Dev.to atau Medium tentang perjalanan belajar DevOps
- [ ] Topik bisa: "How I Built a Full DevOps Pipeline on a Single PC with WSL"
- [ ] Sertakan diagram, screenshot, dan lessons learned

### Interview Prep

Siapkan jawaban untuk pertanyaan berikut (tulis di `docs/interview-prep.md`):

```
1. Jelaskan perbedaan container dan virtual machine.
2. Apa itu CI/CD? Jelaskan pipeline yang kamu bangun.
3. Bagaimana cara kamu mengelola secrets di project ini?
4. Apa yang terjadi saat kamu delete pod di Kubernetes?
5. Jelaskan apa itu Prometheus dan bagaimana cara kerjanya.
6. Bagaimana kamu memastikan Docker image aman?
7. Apa itu idempotent dalam konteks Ansible?
8. Jelaskan flow request dari user ke app di project kamu.
9. Bagaimana cara troubleshoot jika app tidak bisa connect ke database?
10. Apa yang kamu pelajari paling banyak dari project ini?
```

---

> **Selamat!** Jika kamu sudah sampai di sini dan menyelesaikan semua modul, kamu sudah punya fondasi kuat sebagai Junior DevOps Engineer. Semua yang dikerjakan berjalan di 1 PC + WSL2 — bukti bahwa kamu tidak butuh cloud mahal untuk belajar DevOps. Langkah selanjutnya: apply ke posisi Junior DevOps, terus belajar, dan ekspansi ke cloud (AWS Free Tier / GCP Free Tier) ketika sudah siap.
