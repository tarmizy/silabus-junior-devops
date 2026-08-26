# Modul 9 — Monitoring & Logging

> **Durasi:** 2 Minggu | **Environment:** WSL2 Ubuntu + Docker Compose
> **Prasyarat:** Modul 1–8 selesai

---

## Objektif

Setelah menyelesaikan modul ini, kamu mampu:

1. Men-deploy stack monitoring (Prometheus + Grafana) di lokal
2. Membuat dashboard Grafana untuk sistem dan container metrics
3. Mengkonfigurasi alerting
4. Men-deploy centralized logging (Loki + Promtail)
5. Menulis query PromQL dan LogQL dasar

---

## Persiapan

```bash
mkdir -p ~/devops-lab/monitoring-labs
cd ~/devops-lab/monitoring-labs
```

---

## Latihan 9.1 — Prometheus + Grafana + Node Exporter

### Tugas

Buat stack monitoring via Docker Compose:

```bash
mkdir -p prometheus grafana/provisioning/datasources grafana/provisioning/dashboards
```

**`prometheus/prometheus.yml`:**

```yaml
# TODO: Tulis konfigurasi Prometheus
# global:
#   scrape_interval: 15s
#   evaluation_interval: 15s
#
# scrape_configs:
#   - job_name: 'prometheus'
#     static_configs:
#       - targets: ['localhost:9090']
#
#   - job_name: 'node-exporter'
#     static_configs:
#       - targets: ['node-exporter:9100']
```

**`grafana/provisioning/datasources/prometheus.yml`:**

```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
```

**`docker-compose.yml`:**

```yaml
# TODO: Tulis docker-compose.yml dengan services:
#
# prometheus:
#   image: prom/prometheus:latest
#   ports: 9090:9090
#   volumes: bind mount prometheus.yml
#   command: --config.file=/etc/prometheus/prometheus.yml
#
# node-exporter:
#   image: prom/node-exporter:latest
#   ports: 9100:9100
#   (catatan: di WSL, beberapa metrics mungkin terbatas)
#
# grafana:
#   image: grafana/grafana:latest
#   ports: 3000:3000
#   environment:
#     GF_SECURITY_ADMIN_PASSWORD: devops123
#   volumes: bind mount provisioning/
#
# network: monitoring
```

### Deploy & Verifikasi

```bash
docker compose up -d

# Cek Prometheus: http://localhost:9090
# - Status > Targets: semua harus UP
# - Coba query: up
# - Coba query: node_cpu_seconds_total

# Cek Grafana: http://localhost:3000
# - Login: admin / devops123
# - Data Sources > Prometheus harus sudah ada (auto-provisioned)
```

### Buat Dashboard

Di Grafana, buat dashboard "System Overview" dengan panel berikut:

```
Panel 1: CPU Usage (%)
Query: 100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
Visualization: Gauge atau Stat

Panel 2: Memory Usage (%)
Query: (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
Visualization: Gauge atau Stat

Panel 3: Disk Usage (%)
Query: (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100
Visualization: Gauge atau Stat

Panel 4: Network Traffic (bytes/sec)
Query (receive): rate(node_network_receive_bytes_total{device="eth0"}[5m])
Query (transmit): rate(node_network_transmit_bytes_total{device="eth0"}[5m])
Visualization: Time series (2 series)
```

### Tips Grafana Dashboard

```
1. Klik "+" > "New Dashboard"
2. "Add visualization"
3. Pilih datasource "Prometheus"
4. Masukkan PromQL query
5. Pilih visualization type
6. Atur title, unit, thresholds
7. Save dashboard
```

### Kriteria Selesai

- [ ] Prometheus scraping node-exporter (Targets = UP)
- [ ] Grafana terhubung ke Prometheus
- [ ] Dashboard "System Overview" dengan 4 panel berfungsi
- [ ] Bisa menjelaskan fungsi setiap PromQL query

---

## Latihan 9.2 — Container Monitoring dengan cAdvisor

### Tugas

Tambahkan cAdvisor ke docker-compose:

```yaml
# Tambahkan service ini ke docker-compose.yml:
#
# cadvisor:
#   image: gcr.io/cadvisor/cadvisor:latest
#   ports: 8080:8080
#   volumes:
#     - /:/rootfs:ro
#     - /var/run:/var/run:ro
#     - /sys:/sys:ro
#     - /var/lib/docker/:/var/lib/docker:ro
#   privileged: true
```

Tambahkan scrape config di `prometheus.yml`:

```yaml
  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']
```

```bash
# Restart stack
docker compose down
docker compose up -d

# Verifikasi cAdvisor: http://localhost:8080
# Verifikasi Prometheus target cadvisor: UP
```

### Buat Dashboard Container Monitoring

```
Panel 1: CPU per Container
Query: rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100
Legend: {{ name }}

Panel 2: Memory per Container
Query: container_memory_usage_bytes{name!=""}
Legend: {{ name }}
Unit: bytes(SI)

Panel 3: Network RX per Container
Query: rate(container_network_receive_bytes_total{name!=""}[5m])
Legend: {{ name }}

Panel 4: Running Containers Count
Query: count(container_last_seen{name!=""})
Visualization: Stat
```

### Kriteria Selesai

- [ ] cAdvisor berjalan dan di-scrape Prometheus
- [ ] Dashboard container monitoring menampilkan data per container
- [ ] Bisa membedakan metrics host (node_exporter) vs container (cAdvisor)

---

## Latihan 9.3 — Alerting

### Tugas

Setup alert di Grafana yang mengirim notifikasi:

```bash
# 1. Buat webhook receiver (gratis, untuk testing)
# Buka https://webhook.site — copy URL unik kamu

# 2. Di Grafana:
# Alerting > Contact points > New contact point
# - Name: webhook-test
# - Type: Webhook
# - URL: (paste URL dari webhook.site)
# - Test: klik "Test" — cek apakah webhook.site menerima

# 3. Buat Alert Rule:
# Alerting > Alert rules > New alert rule
# - Name: High Memory Usage
# - Query: (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
# - Condition: IS ABOVE 80
# - Evaluate every: 1m
# - For: 2m (trigger setelah 2 menit berturut-turut)
# - Contact point: webhook-test
```

### Trigger Alert (untuk testing)

```bash
# Install stress tool
sudo apt install stress-ng -y

# Gunakan 80% memory selama 3 menit
stress-ng --vm 2 --vm-bytes 80% -t 180s

# Amati di Grafana:
# - Dashboard memory panel naik
# - Alert status berubah: Normal → Pending → Firing
# - Webhook.site menerima notifikasi

# Setelah stress-ng selesai:
# - Memory turun
# - Alert: Firing → Resolved
# - Webhook.site menerima "resolved" notification
```

### Kriteria Selesai

- [ ] Contact point (webhook) terkonfigurasi dan tested
- [ ] Alert rule "High Memory" terbuat
- [ ] Alert bisa di-trigger (via stress test) dan webhook menerima notifikasi
- [ ] Alert resolved ketika kondisi kembali normal

---

## Latihan 9.4 — Centralized Logging: Loki + Promtail

### Tugas

Tambahkan Loki dan Promtail ke stack:

```yaml
# Tambahkan ke docker-compose.yml:
#
# loki:
#   image: grafana/loki:latest
#   ports: 3100:3100
#   command: -config.file=/etc/loki/local-config.yaml
#
# promtail:
#   image: grafana/promtail:latest
#   volumes:
#     - /var/log:/var/log:ro
#     - /var/lib/docker/containers:/var/lib/docker/containers:ro
#     - ./promtail/config.yml:/etc/promtail/config.yml:ro
#   command: -config.file=/etc/promtail/config.yml
```

**`promtail/config.yml`:**

```yaml
# TODO: Tulis konfigurasi Promtail
# server:
#   http_listen_port: 9080
#
# positions:
#   filename: /tmp/positions.yaml
#
# clients:
#   - url: http://loki:3100/loki/api/v1/push
#
# scrape_configs:
#   - job_name: docker
#     static_configs:
#       - targets: [localhost]
#         labels:
#           job: docker
#           __path__: /var/lib/docker/containers/**/*.log
#     pipeline_stages:
#       - docker: {}
```

Tambahkan Loki sebagai datasource di Grafana provisioning:

```yaml
# grafana/provisioning/datasources/loki.yml
apiVersion: 1
datasources:
  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100
```

```bash
docker compose down
docker compose up -d

# Verifikasi Loki: curl http://localhost:3100/ready
# Di Grafana: Data Sources > Loki harus ada
```

### Buat Log Dashboard

Di Grafana:

```
Panel 1: Log Stream (semua container)
Datasource: Loki
Query: {job="docker"}
Visualization: Logs

Panel 2: Log Volume per Container
Datasource: Loki
Query: sum by (container_name) (count_over_time({job="docker"}[5m]))
Visualization: Bar chart

Panel 3: Error Logs Only
Datasource: Loki
Query: {job="docker"} |= "error" or {job="docker"} |= "ERROR"
Visualization: Logs
```

### Test — Generate Logs

```bash
# Jalankan container yang generate log banyak
docker run -d --name log-generator alpine sh -c \
  'while true; do echo "[$(date)] INFO: Health check OK"; sleep 2; done'

docker run -d --name error-generator alpine sh -c \
  'while true; do echo "[$(date)] ERROR: Connection timeout"; sleep 5; done'

# Buka Grafana > Explore > Loki
# Query: {job="docker"} |= "ERROR"
# Harus muncul log dari error-generator

# Cleanup
docker stop log-generator error-generator
docker rm log-generator error-generator
```

### Kriteria Selesai

- [ ] Loki + Promtail berjalan dan mengumpulkan log
- [ ] Log container visible di Grafana
- [ ] Bisa filter log by container dan keyword
- [ ] Dashboard log berfungsi

---

## Latihan 9.5 — PromQL Cheatsheet

### Tugas

Buat file `~/devops-lab/docs/promql-cheatsheet.md`:

```markdown
# PromQL Cheatsheet

## Instant Queries
| Query | Deskripsi |
|-------|-----------|
| `up` | Status target (1=up, 0=down) |
| `node_memory_MemTotal_bytes` | Total memory |
| ... | ... |

## Range Queries (rate/increase)
| Query | Deskripsi |
|-------|-----------|
| `rate(node_cpu_seconds_total{mode="idle"}[5m])` | CPU idle rate 5 menit |
| ... | ... |

## Aggregation
| Query | Deskripsi |
|-------|-----------|
| `avg(...)` | Rata-rata |
| `sum(...)` | Total |
| `count(...)` | Jumlah |
| `topk(3, ...)` | Top 3 |
| ... | ... |

## Useful Formulas
| Metric | Formula |
|--------|---------|
| CPU Usage % | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` |
| Memory Usage % | ... |
| Disk Usage % | ... |
| Network throughput | ... |
| Container CPU | ... |
```

Tulis minimal 15 query dengan penjelasan. Test setiap query di Prometheus UI (`http://localhost:9090`).

### Kriteria Selesai

- [ ] File cheatsheet berisi minimal 15 query
- [ ] Setiap query sudah di-test di Prometheus
- [ ] Bisa menjelaskan perbedaan `rate()` vs `increase()` vs `irate()`

---

## Checklist Akhir Modul 9

- [ ] Stack Prometheus + Grafana + node_exporter + cAdvisor berjalan
- [ ] Dashboard System Overview (4 panel) berfungsi
- [ ] Dashboard Container Monitoring berfungsi
- [ ] Alert rule terkonfigurasi dan bisa di-trigger
- [ ] Loki + Promtail berjalan, log visible di Grafana
- [ ] PromQL cheatsheet lengkap dan tested
- [ ] Semua config files di-push ke GitHub
