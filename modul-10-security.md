# Modul 10 — Security Basics (DevSecOps)

> **Durasi:** 1 Minggu | **Environment:** WSL2 Ubuntu + Docker + Minikube
> **Prasyarat:** Modul 1–9 selesai

---

## Objektif

Setelah menyelesaikan modul ini, kamu mampu:

1. Mengkonfigurasi SSH dengan key-based authentication
2. Melakukan vulnerability scan pada Docker images
3. Mengamankan container (non-root, healthcheck)
4. Mengkonfigurasi RBAC di Kubernetes

---

## Latihan 10.1 — SSH Hardening

### Tugas

```bash
# A. Generate SSH keypair (jika belum ada dari modul 3)
ssh-keygen -t ed25519 -C "devops-lab" -f ~/.ssh/devops_key
# ed25519 lebih aman dan cepat dari RSA

# B. Buat SSH config untuk multiple host
cat > ~/.ssh/config << 'EOF'
# DevOps Lab SSH Config

Host web1
  HostName localhost
  Port 2221
  User root
  IdentityFile ~/.ssh/devops_key

Host web2
  HostName localhost
  Port 2222
  User root
  IdentityFile ~/.ssh/devops_key

Host github
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519

# Default settings for all hosts
Host *
  ServerAliveInterval 60
  ServerAliveCountMax 3
  AddKeysToAgent yes
EOF

chmod 600 ~/.ssh/config

# C. Setup SSH ke Docker container (dari modul 7)
# Start container jika belum jalan
docker run -d --name ssh-target -p 2221:22 ansible-target 2>/dev/null || true

# Copy public key ke container
ssh-copy-id -i ~/.ssh/devops_key -p 2221 -o StrictHostKeyChecking=no root@localhost

# Test login tanpa password
ssh web1 hostname
# Harus berhasil TANPA diminta password

# D. Disable password authentication di container
ssh web1 "sed -i 's/PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config"
ssh web1 "kill -HUP \$(cat /var/run/sshd.pid)"

# Test: login dengan password harus GAGAL sekarang
ssh -o PubkeyAuthentication=no root@localhost -p 2221
# Permission denied (publickey).
```

### Deliverable

Buat `~/devops-lab/docs/ssh-security.md` yang menjelaskan:
- Kenapa key-based auth lebih aman dari password
- Perbedaan `ed25519` vs `rsa`
- Apa itu SSH agent forwarding dan kapan diperlukan
- Best practices SSH (disable root login, change port, fail2ban)

### Kriteria Selesai

- [ ] SSH keypair ed25519 dibuat
- [ ] SSH config dengan aliases berfungsi
- [ ] Key-based auth bekerja, password auth disabled
- [ ] Dokumentasi SSH security ditulis

---

## Latihan 10.2 — Docker Image Vulnerability Scan

### Tugas

```bash
# A. Install Trivy
sudo apt install wget apt-transport-https gnupg -y
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo "deb https://aquasecurity.github.io/trivy-repo/deb generic main" | sudo tee /etc/apt/sources.list.d/trivy.list
sudo apt update
sudo apt install trivy -y

# Alternatif (jika repo di atas gagal):
# docker run --rm aquasec/trivy image nginx:alpine

# B. Scan 5 image populer
IMAGES=("nginx:latest" "nginx:alpine" "node:20" "python:3.12-slim" "postgres:16-alpine")

for img in "${IMAGES[@]}"; do
  echo "==============================="
  echo "Scanning: $img"
  echo "==============================="
  trivy image --severity HIGH,CRITICAL "$img"
  echo ""
done

# C. Scan dengan output tabel ringkas
trivy image --severity CRITICAL,HIGH --format table nginx:latest

# D. Scan dengan output JSON (untuk CI/CD)
trivy image --format json --output scan-nginx.json nginx:latest

# E. Scan image kamu sendiri
trivy image DOCKERHUB_USERNAME/cicd-demo:latest
```

### Deliverable

Buat `~/devops-lab/docs/security-scan.md`:

```markdown
# Docker Image Security Scan Report

Tanggal: YYYY-MM-DD
Tool: Trivy vX.X.X

## Hasil Scan

| Image | CRITICAL | HIGH | MEDIUM | LOW | Total |
|-------|----------|------|--------|-----|-------|
| nginx:latest | ? | ? | ? | ? | ? |
| nginx:alpine | ? | ? | ? | ? | ? |
| node:20 | ? | ? | ? | ? | ? |
| python:3.12-slim | ? | ? | ? | ? | ? |
| postgres:16-alpine | ? | ? | ? | ? | ? |

## Temuan Penting
- Image mana yang paling banyak vulnerability?
- Apakah alpine variants lebih aman?
- Vulnerability apa yang paling umum ditemukan?

## Rekomendasi
- ...
- ...
```

### Kriteria Selesai

- [ ] Trivy terinstall dan bisa scan image
- [ ] 5 image di-scan, hasilnya didokumentasikan
- [ ] Bisa menjelaskan perbedaan CRITICAL vs HIGH vs MEDIUM
- [ ] Paham kenapa alpine/slim biasanya lebih sedikit vulnerability

---

## Latihan 10.3 — Secure Dockerfile

### Tugas

Refactor Dockerfile dari modul sebelumnya agar lebih aman:

```bash
cd ~/devops-lab/docker-labs/node-app
```

**Sebelum (tidak aman):**

```dockerfile
FROM node:20
WORKDIR /app
COPY . .
RUN npm install
EXPOSE 3000
CMD ["npm", "start"]
```

**Sesudah (aman) — kamu implementasikan:**

```dockerfile
# TODO: Buat Dockerfile.secure yang memenuhi checklist:
#
# [ ] Multi-stage build (pisahkan build dan runtime)
# [ ] Base image minimal (alpine atau slim)
# [ ] Non-root user
#     RUN addgroup -S appgroup && adduser -S appuser -G appgroup
# [ ] COPY dengan --chown
#     COPY --chown=appuser:appgroup ...
# [ ] USER directive sebelum CMD
#     USER appuser
# [ ] HEALTHCHECK
#     HEALTHCHECK --interval=30s --timeout=3s CMD ...
# [ ] Tidak ada secrets di image
# [ ] .dockerignore lengkap
# [ ] Pin base image version (bukan :latest)
# [ ] Minimal packages (--no-cache untuk apk, --no-install-recommends untuk apt)
```

```bash
# Build kedua versi
docker build -f Dockerfile -t myapp:insecure .
docker build -f Dockerfile.secure -t myapp:secure .

# Scan kedua versi
trivy image myapp:insecure > scan-insecure.txt
trivy image myapp:secure > scan-secure.txt

# Bandingkan
echo "=== INSECURE ==="
grep -c "CRITICAL\|HIGH" scan-insecure.txt || echo "0 issues"
echo "=== SECURE ==="
grep -c "CRITICAL\|HIGH" scan-secure.txt || echo "0 issues"

# Bandingkan ukuran
docker images | grep myapp

# Test non-root user
docker run --rm myapp:secure whoami
# Harus output: appuser (BUKAN root)

# Test read-only filesystem (bonus)
docker run --rm --read-only myapp:secure ls /tmp
```

### Kriteria Selesai

- [ ] Dockerfile.secure memenuhi semua checklist keamanan
- [ ] Image secure lebih kecil dan lebih sedikit vulnerability
- [ ] Container berjalan sebagai non-root user
- [ ] HEALTHCHECK terkonfigurasi

---

## Latihan 10.4 — Kubernetes RBAC

### Tugas

```bash
# Pastikan minikube berjalan
minikube status || minikube start

# A. Buat namespace
kubectl create namespace staging
kubectl create namespace production

# B. Buat ServiceAccount
kubectl create serviceaccount deploy-bot -n staging

# C. Buat Role — hanya boleh manage deployments dan services
cat > ~/devops-lab/k8s-labs/manifests/rbac.yaml << 'EOF'
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployer
  namespace: staging
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "create", "update", "patch"]
- apiGroups: [""]
  resources: ["services"]
  verbs: ["get", "list", "create", "update", "patch"]
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: deploy-bot-binding
  namespace: staging
subjects:
- kind: ServiceAccount
  name: deploy-bot
  namespace: staging
roleRef:
  kind: Role
  name: deployer
  apiGroup: rbac.authorization.k8s.io
EOF

kubectl apply -f ~/devops-lab/k8s-labs/manifests/rbac.yaml

# D. Test — apa yang BOLEH dilakukan deploy-bot
kubectl auth can-i create deployments -n staging --as=system:serviceaccount:staging:deploy-bot
# yes

kubectl auth can-i get pods -n staging --as=system:serviceaccount:staging:deploy-bot
# yes

# E. Test — apa yang TIDAK BOLEH dilakukan deploy-bot
kubectl auth can-i delete deployments -n staging --as=system:serviceaccount:staging:deploy-bot
# no

kubectl auth can-i create deployments -n production --as=system:serviceaccount:staging:deploy-bot
# no (salah namespace)

kubectl auth can-i get secrets -n staging --as=system:serviceaccount:staging:deploy-bot
# no (tidak ada di rules)

# F. Coba deploy sebagai deploy-bot
kubectl create deployment test-app --image=nginx:alpine -n staging \
  --as=system:serviceaccount:staging:deploy-bot
# Harus berhasil

kubectl delete deployment test-app -n staging \
  --as=system:serviceaccount:staging:deploy-bot
# Harus GAGAL (tidak punya verb "delete")

# G. Cleanup
kubectl delete namespace staging
kubectl delete namespace production
```

### Deliverable

Buat `~/devops-lab/docs/rbac-explained.md`:

```markdown
# Kubernetes RBAC — Catatan

## Komponen RBAC
- **ServiceAccount:** ...
- **Role:** ...
- **ClusterRole:** ...
- **RoleBinding:** ...
- **ClusterRoleBinding:** ...

## Perbedaan Role vs ClusterRole
- ...

## Principle of Least Privilege
- ...

## Contoh skenario
- Developer: bisa deploy ke staging, read-only di production
- CI/CD bot: bisa create/update deployment dan service
- Monitoring: hanya bisa read pods, nodes, metrics
```

### Kriteria Selesai

- [ ] RBAC (Role + RoleBinding + ServiceAccount) terkonfigurasi
- [ ] deploy-bot BISA create deployment di staging
- [ ] deploy-bot TIDAK BISA delete atau akses namespace lain
- [ ] Dokumentasi RBAC ditulis

---

## Checklist Akhir Modul 10

- [ ] SSH key-based auth bekerja, password auth disabled
- [ ] 5 Docker image di-scan, laporan vulnerability dibuat
- [ ] Dockerfile secure (non-root, healthcheck, minimal base)
- [ ] RBAC Kubernetes terkonfigurasi dan tested
- [ ] Semua dokumentasi security di-push ke GitHub
