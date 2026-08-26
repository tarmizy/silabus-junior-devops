# Modul 5 — Docker & Containerization

> **Durasi:** 3 Minggu | **Environment:** WSL2 Ubuntu + Docker Desktop
> **Prasyarat:** Modul 1–4 selesai

---

## Objektif

Setelah menyelesaikan modul ini, kamu mampu:

1. Memahami konsep container dan perbedaannya dengan VM
2. Menulis Dockerfile yang optimal (multi-stage, minimal size)
3. Mengelola volume, network, dan multi-container stack
4. Menggunakan Docker Compose untuk orchestrate lokal

---

## Persiapan

```bash
# Install Docker di WSL2
# Opsi 1: Docker Desktop for Windows (recommended, GUI)
# Opsi 2: Docker Engine langsung di WSL
sudo apt update
sudo apt install docker.io docker-compose-v2 -y
sudo usermod -aG docker $USER
# Logout & login ulang agar group docker aktif
newgrp docker

# Verifikasi
docker --version
docker run hello-world
```

---

## Latihan 5.1 — Docker Basics & Dockerfile

### Tugas A — Explore Docker Commands

```bash
# 1. Pull dan jalankan container
docker pull nginx:alpine
docker run -d --name web-test -p 8080:80 nginx:alpine
# Buka browser: http://localhost:8080

# 2. Lihat container yang berjalan
docker ps
docker ps -a   # termasuk yang stopped

# 3. Lihat log container
docker logs web-test
docker logs -f web-test   # follow (realtime)

# 4. Masuk ke dalam container
docker exec -it web-test sh
# Di dalam container:
ls /usr/share/nginx/html/
cat /etc/nginx/nginx.conf
exit

# 5. Inspect container (lihat detail lengkap)
docker inspect web-test | head -50

# 6. Lihat resource usage
docker stats --no-stream

# 7. Stop dan hapus
docker stop web-test
docker rm web-test
```

### Tugas B — Buat Dockerfile Node.js

```bash
# 1. Buat project folder
mkdir -p ~/devops-lab/docker-labs/node-app
cd ~/devops-lab/docker-labs/node-app

# 2. Buat app sederhana
cat > package.json << 'EOF'
{
  "name": "devops-node-app",
  "version": "1.0.0",
  "scripts": { "start": "node server.js" },
  "dependencies": { "express": "^4.18.0" }
}
EOF

cat > server.js << 'EOF'
const express = require('express');
const os = require('os');
const app = express();
const PORT = process.env.PORT || 3000;

app.get('/', (req, res) => {
  res.json({
    message: 'Hello from DevOps Lab!',
    hostname: os.hostname(),
    platform: os.platform(),
    uptime: process.uptime(),
    timestamp: new Date().toISOString()
  });
});

app.get('/health', (req, res) => {
  res.json({ status: 'healthy' });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
EOF
```

```dockerfile
# 3. Buat Dockerfile (VERSI 1 — basic, unoptimized)
cat > Dockerfile.basic << 'DOCKERFILE'
FROM node:20
WORKDIR /app
COPY . .
RUN npm install
EXPOSE 3000
CMD ["npm", "start"]
DOCKERFILE

# 4. Buat Dockerfile (VERSI 2 — optimized multi-stage)
cat > Dockerfile << 'DOCKERFILE'
# Stage 1: Install dependencies
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Stage 2: Runtime
FROM node:20-alpine
WORKDIR /app

# TODO: Tambahkan non-root user
# RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY --from=builder /app/node_modules ./node_modules
COPY server.js .
COPY package.json .

# TODO: Switch ke non-root user
# USER appuser

EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "server.js"]
DOCKERFILE

# 5. Buat .dockerignore
cat > .dockerignore << 'EOF'
node_modules
npm-debug.log
Dockerfile*
.git
.gitignore
README.md
EOF
```

```bash
# 6. Build kedua versi dan bandingkan
docker build -f Dockerfile.basic -t node-app:basic .
docker build -f Dockerfile -t node-app:optimized .

# 7. Bandingkan ukuran
docker images | grep node-app
# Catat: basic vs optimized — berapa persen lebih kecil?

# 8. Jalankan versi optimized
docker run -d --name my-node-app -p 3000:3000 node-app:optimized

# 9. Test
curl http://localhost:3000
curl http://localhost:3000/health

# 10. Push ke Docker Hub (buat akun dulu jika belum)
docker login
docker tag node-app:optimized DOCKERHUB_USERNAME/node-app:v1.0
docker push DOCKERHUB_USERNAME/node-app:v1.0
```

### Kriteria Selesai

- [ ] Kedua Dockerfile berhasil di-build
- [ ] Bisa menjelaskan kenapa multi-stage lebih kecil
- [ ] Image optimized sudah di-push ke Docker Hub
- [ ] `.dockerignore` ada dan benar

---

## Latihan 5.2 — Docker Compose Full Stack

### Deskripsi

Buat stack lengkap: Nginx (reverse proxy) → App (Node.js) → PostgreSQL → Redis.

### Tugas

```bash
mkdir -p ~/devops-lab/docker-labs/fullstack
cd ~/devops-lab/docker-labs/fullstack
```

Buat file `docker-compose.yml`:

```yaml
# TODO: Kamu tulis sendiri docker-compose.yml yang memenuhi requirement berikut:
#
# Services:
#
# 1. nginx (reverse proxy)
#    - Image: nginx:alpine
#    - Port: 80:80
#    - Volume: bind mount custom nginx.conf
#    - Depends on: app
#    - Network: frontend
#
# 2. app (Node.js)
#    - Build dari Dockerfile di ./app/
#    - Port: TIDAK di-expose ke host (hanya via nginx)
#    - Environment: DB_HOST, DB_PORT, DB_NAME, REDIS_HOST, REDIS_PORT
#    - Depends on: db, redis
#    - Network: frontend, backend
#    - Healthcheck
#
# 3. db (PostgreSQL)
#    - Image: postgres:16-alpine
#    - Environment: POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB
#    - Volume: named volume untuk /var/lib/postgresql/data
#    - Port: TIDAK di-expose ke host
#    - Network: backend
#    - Healthcheck: pg_isready
#
# 4. redis
#    - Image: redis:7-alpine
#    - Port: TIDAK di-expose ke host
#    - Network: backend
#    - Healthcheck: redis-cli ping
#
# Networks:
#   frontend: (nginx + app)
#   backend: (app + db + redis)
#
# Volumes:
#   pgdata: (persistent PostgreSQL data)
```

Buat file `nginx/default.conf`:

```nginx
# TODO: Kamu tulis nginx config yang:
# - Listen port 80
# - Proxy pass semua request ke http://app:3000
# - Set header X-Real-IP, X-Forwarded-For, Host
# - Tambahkan location /health yang return 200 langsung
```

Buat app di `app/` directory (copy dari latihan 5.1 atau buat baru yang connect ke Postgres dan Redis).

### Test

```bash
# Start semua services
docker compose up -d

# Cek semua running
docker compose ps

# Cek logs
docker compose logs -f app

# Test akses via nginx
curl http://localhost
curl http://localhost/health

# Cek data persistent: stop dan start ulang
docker compose down
docker compose up -d
# Data di PostgreSQL harus masih ada

# Cek network isolation
docker compose exec db ping nginx    # Harus GAGAL (beda network)
docker compose exec app ping db      # Harus BERHASIL (sama backend)
docker compose exec app ping nginx   # Harus BERHASIL (sama frontend)

# Cleanup
docker compose down -v   # -v untuk hapus volumes juga
```

### Kriteria Selesai

- [ ] `docker compose up -d` menjalankan 4 service tanpa error
- [ ] App bisa diakses via `http://localhost` (melalui Nginx)
- [ ] PostgreSQL data persistent setelah restart
- [ ] Network isolation benar (db tidak bisa akses nginx langsung)

---

## Latihan 5.3 — Image Size Comparison

### Tugas

```bash
mkdir -p ~/devops-lab/docker-labs/size-test
cd ~/devops-lab/docker-labs/size-test

# Buat app Python sederhana
cat > app.py << 'EOF'
from flask import Flask, jsonify
app = Flask(__name__)

@app.route('/')
def hello():
    return jsonify({"message": "Hello from Flask!"})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
EOF

cat > requirements.txt << 'EOF'
flask==3.0.0
EOF

# Buat 3 Dockerfile dengan base berbeda

# Versi 1: Full
cat > Dockerfile.full << 'EOF'
FROM python:3.12
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY app.py .
CMD ["python", "app.py"]
EOF

# Versi 2: Slim
cat > Dockerfile.slim << 'EOF'
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
CMD ["python", "app.py"]
EOF

# Versi 3: Alpine
cat > Dockerfile.alpine << 'EOF'
FROM python:3.12-alpine
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
CMD ["python", "app.py"]
EOF

# Build semua
docker build -f Dockerfile.full -t flask-app:full .
docker build -f Dockerfile.slim -t flask-app:slim .
docker build -f Dockerfile.alpine -t flask-app:alpine .

# Bandingkan ukuran
docker images | grep flask-app
```

### Deliverable

Buat `~/devops-lab/docs/image-comparison.md`:

```markdown
# Docker Image Size Comparison — Python Flask App

| Base Image | Final Size | Build Time | Notes |
|-----------|-----------|-----------|-------|
| python:3.12 | ???MB | ???s | ... |
| python:3.12-slim | ???MB | ???s | ... |
| python:3.12-alpine | ???MB | ???s | ... |

## Kesimpulan
- ...
- Kapan pakai full vs slim vs alpine?
- Trade-off masing-masing?
```

### Kriteria Selesai

- [ ] 3 image berhasil di-build
- [ ] Dokumentasi perbandingan lengkap
- [ ] Bisa menjelaskan kapan pakai base image mana

---

## Latihan 5.4 — Docker Networking

### Tugas

```bash
# A. Buat custom bridge network
docker network create devops-net

# B. Jalankan 2 container di network yang sama
docker run -d --name server-a --network devops-net nginx:alpine
docker run -d --name server-b --network devops-net nginx:alpine

# C. Buktikan bisa komunikasi via nama container
docker exec server-a ping -c 3 server-b
docker exec server-b ping -c 3 server-a
docker exec server-a wget -qO- http://server-b

# D. Buat container di network DEFAULT (bridge)
docker run -d --name server-c nginx:alpine

# E. Buktikan server-c TIDAK bisa akses server-a (beda network)
docker exec server-c ping -c 2 server-a   # Harus gagal

# F. Inspect network
docker network inspect devops-net

# G. Cleanup
docker stop server-a server-b server-c
docker rm server-a server-b server-c
docker network rm devops-net
```

### Kriteria Selesai

- [ ] Container di network yang sama bisa saling komunikasi via nama
- [ ] Container di network berbeda TIDAK bisa komunikasi
- [ ] Bisa menjelaskan perbedaan bridge vs custom bridge vs host network

---

## Latihan 5.5 — Docker Cleanup Script

### Tugas

Buat `scripts/docker-cleanup.sh`:

```bash
#!/bin/bash
set -euo pipefail

# TODO: Implementasikan script yang:
# 1. Tampilkan disk usage sebelum cleanup
#    docker system df
#
# 2. Hapus stopped containers
#    docker container prune -f
#
# 3. Hapus dangling images (untagged)
#    docker image prune -f
#
# 4. Hapus unused volumes
#    docker volume prune -f
#
# 5. Hapus unused networks
#    docker network prune -f
#
# 6. Tampilkan disk usage setelah cleanup
#    docker system df
#
# 7. Tampilkan space yang dihemat (before - after)
#
# Bonus: tambahkan --aggressive flag yang juga hapus
# semua images yang tidak sedang dipakai:
#    docker system prune -a -f
```

### Kriteria Selesai

- [ ] Script membersihkan semua resource Docker yang tidak terpakai
- [ ] Menampilkan disk usage sebelum dan sesudah
- [ ] Menampilkan berapa space yang dihemat

---

## Checklist Akhir Modul 5

- [ ] Paham perbedaan container vs VM
- [ ] Bisa menulis Dockerfile (basic dan multi-stage)
- [ ] Bisa membuat docker-compose.yml multi-service
- [ ] Paham Docker networking (bridge, custom network, DNS)
- [ ] Paham Docker volumes (named volume, bind mount)
- [ ] Image sudah di-push ke Docker Hub
- [ ] Semua file di-push ke GitHub
