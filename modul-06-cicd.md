# Modul 6 — CI/CD Pipeline

> **Durasi:** 2 Minggu | **Environment:** WSL2 + GitHub Actions (gratis)
> **Prasyarat:** Modul 1–5 selesai, app Docker sudah ada

---

## Objektif

Setelah menyelesaikan modul ini, kamu mampu:

1. Memahami konsep CI/CD dan manfaatnya
2. Menulis GitHub Actions workflow dari nol
3. Membangun pipeline: lint → test → build → scan → deploy
4. Mengelola secrets dan environment variables di pipeline

---

## Latihan 6.1 — GitHub Actions: CI Pipeline Dasar

### Persiapan

```bash
# Buat project Node.js dengan test
mkdir -p ~/devops-lab/cicd-demo
cd ~/devops-lab/cicd-demo
git init

cat > package.json << 'EOF'
{
  "name": "cicd-demo",
  "version": "1.0.0",
  "scripts": {
    "start": "node server.js",
    "test": "node test.js",
    "lint": "echo 'Linting passed (placeholder)'"
  },
  "dependencies": { "express": "^4.18.0" }
}
EOF

cat > server.js << 'EOF'
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

function add(a, b) { return a + b; }
function greet(name) { return `Hello, ${name}!`; }

app.get('/', (req, res) => res.json({ message: greet('DevOps') }));
app.get('/health', (req, res) => res.json({ status: 'ok' }));

if (require.main === module) {
  app.listen(PORT, () => console.log(`Running on ${PORT}`));
}
module.exports = { add, greet };
EOF

cat > test.js << 'EOF'
const { add, greet } = require('./server');
let passed = 0, failed = 0;

function assert(name, actual, expected) {
  if (actual === expected) { console.log(`✅ ${name}`); passed++; }
  else { console.log(`❌ ${name}: expected ${expected}, got ${actual}`); failed++; }
}

assert('add(2,3) = 5', add(2, 3), 5);
assert('add(-1,1) = 0', add(-1, 1), 0);
assert('greet("World")', greet('World'), 'Hello, World!');

console.log(`\n${passed} passed, ${failed} failed`);
if (failed > 0) process.exit(1);
EOF
```

### Tugas — Buat Workflow

```bash
mkdir -p .github/workflows

cat > .github/workflows/ci.yml << 'EOF'
name: CI Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run tests
        run: npm test
EOF
```

```bash
# Push ke GitHub
cd ~/devops-lab/cicd-demo
git add .
git commit -m "feat: initial project with CI pipeline"
# Buat repo di GitHub, lalu:
git remote add origin git@github.com:USERNAME/cicd-demo.git
git push -u origin main

# Buka GitHub → tab Actions → lihat pipeline berjalan
```

### Verifikasi

- Buka `https://github.com/USERNAME/cicd-demo/actions`
- Pipeline harus berjalan dan HIJAU (passed)
- Coba buat test yang gagal, push, lihat pipeline MERAH

### Kriteria Selesai

- [ ] Workflow file ada di `.github/workflows/ci.yml`
- [ ] Pipeline berjalan otomatis saat push ke `main`
- [ ] Pipeline HIJAU saat test passed
- [ ] Pipeline MERAH saat test failed (coba rusak test, lalu fix)

---

## Latihan 6.2 — Docker Build & Push di Pipeline

### Tugas

Tambahkan Dockerfile dan stage Docker build ke pipeline:

```bash
# 1. Tambahkan Dockerfile ke project
cd ~/devops-lab/cicd-demo

cat > Dockerfile << 'EOF'
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:20-alpine
WORKDIR /app
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
COPY --from=builder /app/node_modules ./node_modules
COPY server.js package.json ./
USER appuser
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "server.js"]
EOF

cat > .dockerignore << 'EOF'
node_modules
.git
.github
Dockerfile
test.js
*.md
EOF
```

```bash
# 2. Setup GitHub Secrets
# Buka GitHub repo → Settings → Secrets and variables → Actions
# Tambahkan:
#   DOCKERHUB_USERNAME = username docker hub kamu
#   DOCKERHUB_TOKEN    = access token dari Docker Hub (bukan password)
# (Buat token di https://hub.docker.com/settings/security)
```

```yaml
# 3. Update workflow — tambahkan job docker
# Edit .github/workflows/ci.yml, tambahkan job baru:

  build-and-push:
    needs: lint-and-test    # Hanya jalan kalau test passed
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/cicd-demo:latest
            ${{ secrets.DOCKERHUB_USERNAME }}/cicd-demo:${{ github.sha }}
```

```bash
# 4. Commit dan push
git add .
git commit -m "feat: add Docker build and push to CI pipeline"
git push origin main

# 5. Cek di GitHub Actions — harus ada 2 jobs: test → docker build
# 6. Cek di Docker Hub — image harus ter-push dengan 2 tag
```

### Kriteria Selesai

- [ ] Docker build hanya jalan setelah test passed (`needs: lint-and-test`)
- [ ] Docker build hanya jalan di push ke `main` (bukan PR)
- [ ] Image ter-push ke Docker Hub dengan tag `latest` dan commit SHA
- [ ] Secrets tersimpan di GitHub (bukan hardcoded)

---

## Latihan 6.3 — Multi-Job Pipeline dengan Stages

### Tugas

Buat pipeline lengkap dengan 3 stages terpisah:

```yaml
# TODO: Buat workflow baru .github/workflows/full-pipeline.yml
#
# Trigger: push ke main, PR ke main
#
# Jobs:
#
# 1. test
#    - Checkout, setup Node, npm ci, npm test, npm lint
#    - Upload test results sebagai artifact
#
# 2. build (needs: test)
#    - Build Docker image
#    - Simpan image sebagai artifact (docker save)
#    - JANGAN push dulu
#
# 3. security-scan (needs: build)
#    - Download image artifact
#    - Load image (docker load)
#    - Jalankan trivy image scan
#    - Upload scan report sebagai artifact
#    - Fail jika ada CRITICAL vulnerability
#
# 4. deploy (needs: security-scan)
#    - Hanya jalan di push ke main (bukan PR)
#    - Push image ke Docker Hub
#    - Print "Deployed version: $GITHUB_SHA"
```

### Hints

```yaml
# Simpan docker image sebagai artifact:
- name: Save Docker image
  run: docker save cicd-demo:test > /tmp/image.tar

- name: Upload image artifact
  uses: actions/upload-artifact@v4
  with:
    name: docker-image
    path: /tmp/image.tar

# Di job berikutnya, download artifact:
- name: Download image
  uses: actions/download-artifact@v4
  with:
    name: docker-image
    path: /tmp

- name: Load image
  run: docker load < /tmp/image.tar

# Trivy scan:
- name: Run Trivy scan
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: 'cicd-demo:test'
    format: 'table'
    exit-code: '1'
    severity: 'CRITICAL'
```

### Kriteria Selesai

- [ ] 4 jobs terpisah dengan dependency chain: test → build → scan → deploy
- [ ] Artifact di-pass antar jobs (image, test results, scan report)
- [ ] Security scan bisa mem-fail pipeline
- [ ] Deploy hanya jalan di `main` branch

---

## Latihan 6.4 — Security Scan dengan Trivy

### Tugas

Buat workflow khusus security scan yang jalan di setiap PR:

```yaml
# .github/workflows/security.yml
name: Security Scan

on:
  pull_request:
    branches: [main]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build image for scanning
        run: docker build -t scan-target:pr .

      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'scan-target:pr'
          format: 'table'
          exit-code: '1'
          severity: 'CRITICAL,HIGH'

      # TODO: Tambahkan step yang post hasil scan sebagai PR comment
      # Hint: gunakan trivy format 'json', parse, dan github-script action
```

### Test

```bash
# Buat branch baru, ubah sesuatu, buat PR
git checkout -b feature/test-security
echo "// test change" >> server.js
git add . && git commit -m "test: trigger security scan"
git push -u origin feature/test-security
# Buat PR di GitHub → security scan harus jalan
```

### Kriteria Selesai

- [ ] Security scan jalan otomatis di setiap PR
- [ ] Pipeline gagal jika ada CRITICAL atau HIGH vulnerability
- [ ] Hasil scan visible di GitHub Actions log

---

## Latihan 6.5 — (Opsional) Self-Hosted Runner

### Deskripsi

Jalankan GitHub Actions runner di WSL sendiri untuk deploy ke homelab.

### Tugas

```bash
# 1. Di GitHub: repo Settings → Actions → Runners → New self-hosted runner
# Pilih Linux x64, ikuti instruksi download dan konfigurasi

# 2. Setelah runner terdaftar, buat workflow:
cat > .github/workflows/deploy-local.yml << 'EOF'
name: Deploy to Homelab

on:
  workflow_dispatch:   # Manual trigger

jobs:
  deploy:
    runs-on: self-hosted    # Jalan di runner lokal, bukan GitHub
    steps:
      - uses: actions/checkout@v4

      - name: Deploy with Docker Compose
        run: |
          cd ${{ github.workspace }}
          docker compose pull
          docker compose up -d
          docker compose ps

      - name: Health check
        run: |
          sleep 5
          curl -f http://localhost:3000/health || exit 1
          echo "Deploy successful!"
EOF
```

### Kriteria Selesai

- [ ] Self-hosted runner terdaftar dan online di GitHub
- [ ] Workflow `deploy-local` bisa di-trigger manual
- [ ] App ter-deploy di WSL via Docker Compose

---

## Checklist Akhir Modul 6

- [ ] Paham konsep CI vs CD vs CD (Integration, Delivery, Deployment)
- [ ] Bisa menulis GitHub Actions workflow dari nol
- [ ] Pipeline multi-job dengan dependency chain berjalan
- [ ] Docker image di-build dan di-push otomatis
- [ ] Security scan terintegrasi di pipeline
- [ ] Secrets dikelola via GitHub Secrets (bukan hardcoded)
- [ ] Semua workflow file di-push ke GitHub
