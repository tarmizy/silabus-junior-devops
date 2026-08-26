# Modul 8 — Kubernetes Lokal

> **Durasi:** 3 Minggu | **Environment:** WSL2 Ubuntu + Minikube
> **Prasyarat:** Modul 1–7 selesai, Docker berjalan

---

## Objektif

Setelah menyelesaikan modul ini, kamu mampu:

1. Memahami arsitektur Kubernetes (Control Plane, Node, Pod)
2. Men-deploy dan mengelola workload menggunakan kubectl
3. Mengkonfigurasi Service, Ingress, ConfigMap, dan Secret
4. Menggunakan Helm untuk manage chart
5. Melakukan rolling update dan rollback

---

## Persiapan

```bash
# Install minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
rm minikube-linux-amd64

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -sL https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install kubectl /usr/local/bin/kubectl
rm kubectl

# Start minikube (menggunakan Docker driver di WSL)
minikube start --driver=docker --memory=4096 --cpus=2

# Verifikasi
kubectl cluster-info
kubectl get nodes
minikube status

# Install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version

# Buat project directory
mkdir -p ~/devops-lab/k8s-labs/manifests
cd ~/devops-lab/k8s-labs
```

---

## Latihan 8.1 — Kubectl Basics & First Deployment

### Tugas A — Explore Cluster

```bash
# 1. Lihat node
kubectl get nodes
kubectl describe node minikube

# 2. Lihat semua namespace
kubectl get namespaces

# 3. Lihat semua pods di semua namespace
kubectl get pods -A

# 4. Lihat resources apa saja yang bisa dikelola
kubectl api-resources | head -20
```

### Tugas B — Deploy Nginx

```bash
# 1. Deploy nginx imperative way (cepat, untuk testing)
kubectl create deployment nginx-test --image=nginx:alpine --replicas=2

# 2. Lihat deployment
kubectl get deployments
kubectl get pods
kubectl get pods -o wide   # lihat IP dan Node

# 3. Expose sebagai NodePort
kubectl expose deployment nginx-test --type=NodePort --port=80

# 4. Dapatkan URL
minikube service nginx-test --url
# Buka URL di browser

# 5. Lihat detail
kubectl describe deployment nginx-test
kubectl describe service nginx-test
kubectl describe pod <nama-pod>

# 6. Lihat logs
kubectl logs <nama-pod>
kubectl logs -f <nama-pod>   # follow

# 7. Exec ke dalam pod
kubectl exec -it <nama-pod> -- sh
# Di dalam pod:
ls /usr/share/nginx/html/
cat /etc/nginx/nginx.conf
exit

# 8. Scale
kubectl scale deployment nginx-test --replicas=5
kubectl get pods   # harus ada 5
kubectl scale deployment nginx-test --replicas=2

# 9. Cleanup
kubectl delete service nginx-test
kubectl delete deployment nginx-test
```

### Kriteria Selesai

- [ ] Minikube berjalan, kubectl terkoneksi
- [ ] Nginx berhasil di-deploy dan diakses dari browser
- [ ] Bisa exec ke pod, lihat logs, scale up/down

---

## Latihan 8.2 — Declarative YAML Manifests

### Deskripsi

Deploy aplikasi menggunakan YAML manifest (cara yang benar untuk production).

### Tugas

Buat app Node.js/Python sederhana yang membaca config dari environment variable:

```bash
# Buat semua manifest di folder manifests/
cd ~/devops-lab/k8s-labs/manifests
```

**`configmap.yaml`:**

```yaml
# TODO: Buat ConfigMap bernama "app-config" berisi:
# APP_NAME: "DevOps Lab App"
# APP_ENV: "development"
# LOG_LEVEL: "debug"
# API_VERSION: "v1"
```

**`secret.yaml`:**

```yaml
# TODO: Buat Secret bernama "app-secrets" berisi:
# DB_PASSWORD: (base64 encoded)
# API_KEY: (base64 encoded)
#
# Untuk encode:
# echo -n "mypassword123" | base64
# echo -n "sk-devops-key-abc123" | base64
```

**`deployment.yaml`:**

```yaml
# TODO: Buat Deployment bernama "devops-app" dengan:
# - replicas: 3
# - image: nginx:alpine (atau image app kamu dari Docker Hub)
# - resource limits: cpu 200m, memory 128Mi
# - resource requests: cpu 100m, memory 64Mi
# - envFrom: configMapRef ke "app-config"
# - env dari Secret:
#   - DB_PASSWORD dari secret "app-secrets" key "DB_PASSWORD"
# - readinessProbe: httpGet path /health port 80 (atau port app)
# - livenessProbe: httpGet path /health port 80
```

**`service.yaml`:**

```yaml
# TODO: Buat Service bernama "devops-app-svc":
# - type: ClusterIP
# - port: 80
# - targetPort: 80 (atau port app)
# - selector: match labels dari deployment
```

### Deploy & Test

```bash
# Apply semua manifest
kubectl apply -f manifests/

# Cek status
kubectl get all

# Cek ConfigMap
kubectl get configmap app-config -o yaml

# Cek Secret (value masih encoded)
kubectl get secret app-secrets -o yaml

# Cek environment variables di pod
kubectl exec <pod-name> -- env | grep -E "APP_|DB_|API_|LOG_"

# Port forward untuk testing
kubectl port-forward service/devops-app-svc 8080:80
# Buka browser: http://localhost:8080

# Cleanup
kubectl delete -f manifests/
```

### Kriteria Selesai

- [ ] Semua manifest YAML ditulis sendiri (bukan copy-paste lalu jalankan)
- [ ] Deployment berjalan dengan 3 replicas
- [ ] ConfigMap dan Secret terbaca sebagai env vars di pod
- [ ] Resource limits dan probes terkonfigurasi

---

## Latihan 8.3 — Ingress Routing

### Tugas

```bash
# 1. Enable Ingress addon di minikube
minikube addons enable ingress

# Tunggu Ingress controller ready
kubectl get pods -n ingress-nginx --watch
# Tunggu sampai STATUS = Running

# 2. Deploy 2 app berbeda
cat > manifests/app-a.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-a
spec:
  replicas: 2
  selector:
    matchLabels:
      app: app-a
  template:
    metadata:
      labels:
        app: app-a
    spec:
      containers:
      - name: app-a
        image: hashicorp/http-echo
        args: ["-text=Hello from App A!"]
        ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: app-a-svc
spec:
  selector:
    app: app-a
  ports:
  - port: 80
    targetPort: 5678
EOF

# TODO: Buat manifests/app-b.yaml serupa tapi dengan text "Hello from App B!"

# 3. Buat Ingress resource
cat > manifests/ingress.yaml << 'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: devops-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: myapp.local
    http:
      paths:
      - path: /app-a
        pathType: Prefix
        backend:
          service:
            name: app-a-svc
            port:
              number: 80
      - path: /app-b
        pathType: Prefix
        backend:
          service:
            name: app-b-svc
            port:
              number: 80
EOF

# 4. Apply
kubectl apply -f manifests/app-a.yaml
kubectl apply -f manifests/app-b.yaml   # setelah kamu buat
kubectl apply -f manifests/ingress.yaml

# 5. Tambahkan entry di /etc/hosts
echo "$(minikube ip) myapp.local" | sudo tee -a /etc/hosts

# 6. Test routing
curl http://myapp.local/app-a   # "Hello from App A!"
curl http://myapp.local/app-b   # "Hello from App B!"
```

### Kriteria Selesai

- [ ] Ingress controller berjalan
- [ ] 2 app di-deploy dengan service masing-masing
- [ ] Routing path-based bekerja (`/app-a` → App A, `/app-b` → App B)

---

## Latihan 8.4 — Helm Chart: WordPress

### Tugas

```bash
# 1. Tambah repo Bitnami
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# 2. Cari chart WordPress
helm search repo wordpress

# 3. Lihat default values
helm show values bitnami/wordpress > wordpress-values-default.yaml
# Baca file ini — lihat opsi konfigurasi

# 4. Buat custom values
cat > wordpress-values.yaml << 'EOF'
# TODO: Customize values berikut:
# wordpressUsername: admin
# wordpressPassword: devops123
# wordpressBlogName: "DevOps Lab Blog"
#
# mariadb:
#   auth:
#     rootPassword: rootpass123
#     password: wpdbpass123
#
# service:
#   type: NodePort
#
# resources:
#   requests:
#     cpu: 200m
#     memory: 256Mi
#   limits:
#     cpu: 500m
#     memory: 512Mi
#
# persistence:
#   size: 2Gi
EOF

# 5. Install
helm install my-wordpress bitnami/wordpress -f wordpress-values.yaml

# 6. Tunggu sampai ready
kubectl get pods --watch
# Tunggu semua STATUS = Running

# 7. Akses
minikube service my-wordpress --url

# 8. Helm upgrade (ubah blog name)
# Edit wordpress-values.yaml, ubah blogName
helm upgrade my-wordpress bitnami/wordpress -f wordpress-values.yaml

# 9. Lihat history
helm history my-wordpress

# 10. Rollback ke versi sebelumnya
helm rollback my-wordpress 1

# 11. Cleanup
helm uninstall my-wordpress
```

### Kriteria Selesai

- [ ] WordPress berhasil di-deploy via Helm
- [ ] Custom values ter-apply (username, blog name)
- [ ] `helm upgrade` dan `helm rollback` berhasil
- [ ] Paham perbedaan `helm install` vs `kubectl apply`

---

## Latihan 8.5 — CronJob & Jobs

### Tugas

```bash
# 1. Buat Job one-time
cat > manifests/job-backup.yaml << 'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: backup-job
spec:
  template:
    spec:
      containers:
      - name: backup
        image: alpine
        command: ["sh", "-c"]
        args:
        - |
          echo "=== Backup started at $(date) ==="
          echo "Simulating database backup..."
          sleep 5
          echo "Backup completed successfully!"
          echo "Backup file: backup_$(date +%Y%m%d_%H%M%S).sql.gz"
      restartPolicy: Never
  backoffLimit: 3
EOF

kubectl apply -f manifests/job-backup.yaml
kubectl get jobs
kubectl logs job/backup-job

# 2. Buat CronJob (setiap 2 menit untuk testing)
cat > manifests/cronjob-report.yaml << 'EOF'
apiVersion: batch/v1
kind: CronJob
metadata:
  name: system-report
spec:
  schedule: "*/2 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: reporter
            image: alpine
            command: ["sh", "-c"]
            args:
            - |
              echo "=== System Report $(date) ==="
              echo "Hostname: $(hostname)"
              echo "Memory: $(free -m 2>/dev/null || echo 'N/A')"
              echo "Uptime: $(uptime 2>/dev/null || echo 'N/A')"
          restartPolicy: OnFailure
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
EOF

kubectl apply -f manifests/cronjob-report.yaml

# 3. Tunggu 5 menit, cek apakah job berjalan
kubectl get cronjobs
kubectl get jobs
kubectl logs <job-pod-name>

# 4. Cleanup
kubectl delete -f manifests/cronjob-report.yaml
kubectl delete -f manifests/job-backup.yaml
```

### Kriteria Selesai

- [ ] Job one-time berjalan dan selesai (Completed)
- [ ] CronJob berjalan sesuai schedule
- [ ] Log menunjukkan output yang benar
- [ ] Paham perbedaan Job vs CronJob vs Deployment

---

## Latihan 8.6 — Rolling Update & Self-Healing

### Tugas

```bash
# 1. Deploy app v1
kubectl create deployment web-app --image=nginx:1.24-alpine --replicas=3
kubectl expose deployment web-app --port=80 --type=NodePort

# 2. Catat versi image saat ini
kubectl describe deployment web-app | grep Image

# 3. Rolling update ke v2
kubectl set image deployment/web-app nginx=nginx:1.25-alpine

# 4. Amati rolling update
kubectl rollout status deployment/web-app
kubectl get pods --watch   # di terminal lain

# 5. Cek history
kubectl rollout history deployment/web-app

# 6. Rollback ke versi sebelumnya
kubectl rollout undo deployment/web-app
kubectl describe deployment web-app | grep Image
# Harus kembali ke nginx:1.24-alpine

# 7. Self-healing test
kubectl get pods
# Catat nama salah satu pod
kubectl delete pod <nama-pod>
kubectl get pods
# K8s harus otomatis membuat pod pengganti!
# Catat: berapa detik sampai pod baru Running?

# 8. Cleanup
kubectl delete deployment web-app
kubectl delete service web-app
```

### Kriteria Selesai

- [ ] Rolling update berjalan tanpa downtime (pod baru Ready sebelum pod lama dihapus)
- [ ] Rollback mengembalikan ke versi sebelumnya
- [ ] Delete pod → K8s otomatis buat pengganti (self-healing)
- [ ] Bisa menjelaskan strategi RollingUpdate vs Recreate

---

## Checklist Akhir Modul 8

- [ ] Minikube cluster berjalan di WSL
- [ ] Bisa membuat Deployment, Service, ConfigMap, Secret dari YAML
- [ ] Ingress routing path-based bekerja
- [ ] Helm install, upgrade, dan rollback berhasil
- [ ] CronJob berjalan sesuai schedule
- [ ] Rolling update dan self-healing dipahami
- [ ] Semua manifest YAML di-push ke GitHub
