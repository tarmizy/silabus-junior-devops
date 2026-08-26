# Modul 7 — Configuration Management: Ansible

> **Durasi:** 2 Minggu | **Environment:** WSL2 Ubuntu + Docker containers sebagai target
> **Prasyarat:** Modul 1–6 selesai

---

## Objektif

Setelah menyelesaikan modul ini, kamu mampu:

1. Menginstall dan mengkonfigurasi Ansible
2. Menulis playbook yang idempotent
3. Membuat reusable roles
4. Manage multi-host menggunakan Docker container sebagai server simulasi
5. Menggunakan Ansible Vault untuk secrets

---

## Persiapan

```bash
sudo apt update
sudo apt install ansible -y
ansible --version

# Buat project directory
mkdir -p ~/devops-lab/ansible-labs
cd ~/devops-lab/ansible-labs
```

---

## Latihan 7.1 — Ansible Basics: Localhost

### Tugas A — Inventory & Ad-hoc Commands

```bash
# 1. Buat inventory file
cat > inventory.ini << 'EOF'
[local]
localhost ansible_connection=local
EOF

# 2. Test koneksi
ansible -i inventory.ini local -m ping
# Output: localhost | SUCCESS => { "ping": "pong" }

# 3. Ad-hoc: cek disk space
ansible -i inventory.ini local -m shell -a "df -h /"

# 4. Ad-hoc: cek memory
ansible -i inventory.ini local -m shell -a "free -m"

# 5. Ad-hoc: install package (jika belum ada)
ansible -i inventory.ini local -m apt -a "name=tree state=present" --become

# 6. Ad-hoc: jalankan lagi (buktikan idempotent)
ansible -i inventory.ini local -m apt -a "name=tree state=present" --become
# Output harus "changed=false" — artinya tidak ada perubahan

# 7. Ad-hoc: buat file
ansible -i inventory.ini local -m copy -a "content='Hello Ansible\n' dest=/tmp/ansible-test.txt"

# 8. Verifikasi
cat /tmp/ansible-test.txt
```

### Tugas B — Ansible Config

```bash
# Buat ansible.cfg agar tidak perlu -i inventory.ini terus-menerus
cat > ansible.cfg << 'EOF'
[defaults]
inventory = inventory.ini
host_key_checking = False
retry_files_enabled = False

[privilege_escalation]
become = True
become_method = sudo
EOF

# Sekarang cukup:
ansible local -m ping
```

### Kriteria Selesai

- [ ] `ansible local -m ping` berhasil
- [ ] Ad-hoc command berjalan (disk, memory, install package)
- [ ] Paham arti `changed=true` vs `changed=false` (idempotent)

---

## Latihan 7.2 — Playbook: Setup Dev Environment

### Tugas

Buat file `playbooks/setup-dev.yml`:

```yaml
---
# TODO: Tulis playbook yang menginstall semua dev tools
# Requirement:
#
# 1. Update apt cache
#
# 2. Install packages (dalam 1 task, gunakan loop atau list):
#    - git, curl, wget, vim, htop, tree, jq, unzip
#    - python3, python3-pip
#    - nodejs (via apt atau nodesource)
#    - docker.io, docker-compose-v2
#
# 3. Pastikan Docker service running dan enabled
#
# 4. Buat directory structure:
#    - /opt/devops/scripts
#    - /opt/devops/configs
#    - /opt/devops/logs
#
# 5. Copy file template MOTD (Message of the Day)
#    ke /etc/motd yang menampilkan:
#    "Welcome to DevOps Lab Server - Managed by Ansible"
#
# 6. Set timezone ke Asia/Jakarta
#
# Tips:
# - Gunakan module: apt, service, file, copy, timezone
# - Tambahkan tags: packages, docker, directories, config
# - Gunakan become: true (root)
```

### Test

```bash
# Dry run (check mode — tidak benar-benar menjalankan)
ansible-playbook playbooks/setup-dev.yml --check

# Run pertama (banyak changed)
ansible-playbook playbooks/setup-dev.yml

# Run kedua (harus changed=0 — idempotent!)
ansible-playbook playbooks/setup-dev.yml

# Run hanya tag tertentu
ansible-playbook playbooks/setup-dev.yml --tags packages
ansible-playbook playbooks/setup-dev.yml --tags docker
```

### Kriteria Selesai

- [ ] Playbook berjalan tanpa error
- [ ] Run ke-2 menunjukkan `changed=0`
- [ ] Semua package terinstall
- [ ] MOTD berubah
- [ ] Tags berfungsi

---

## Latihan 7.3 — Ansible Role: Webserver

### Tugas

Buat role terstruktur untuk setup Nginx webserver:

```bash
# Generate role skeleton
mkdir -p roles
cd ~/devops-lab/ansible-labs
ansible-galaxy init roles/webserver

# Struktur yang dihasilkan:
# roles/webserver/
# ├── defaults/main.yml     ← variabel default
# ├── handlers/main.yml     ← handler (restart, reload)
# ├── tasks/main.yml        ← task utama
# ├── templates/             ← Jinja2 templates
# └── vars/main.yml         ← variabel prioritas tinggi
```

Isi file-file berikut:

**`roles/webserver/defaults/main.yml`:**

```yaml
---
# TODO: Definisikan variabel default
# nginx_port: 80
# nginx_server_name: localhost
# nginx_root: /var/www/html
# nginx_worker_processes: auto
# nginx_worker_connections: 1024
# app_name: "DevOps Lab"
```

**`roles/webserver/tasks/main.yml`:**

```yaml
---
# TODO: Tulis tasks berikut:
#
# 1. Install nginx
#    Module: apt
#    Tags: install
#
# 2. Copy nginx.conf dari template
#    Module: template
#    Source: nginx.conf.j2
#    Dest: /etc/nginx/sites-available/default
#    Notify: restart nginx
#    Tags: config
#
# 3. Copy custom index.html dari template
#    Module: template
#    Source: index.html.j2
#    Dest: "{{ nginx_root }}/index.html"
#    Tags: content
#
# 4. Pastikan nginx service running dan enabled
#    Module: service
#    Tags: service
#
# 5. Buka firewall port (jika ufw aktif)
#    Module: ufw
#    Rule: allow {{ nginx_port }}/tcp
#    Tags: firewall
```

**`roles/webserver/handlers/main.yml`:**

```yaml
---
# TODO: Definisikan handlers
# - name: restart nginx
#   service: name=nginx state=restarted
#
# - name: reload nginx
#   service: name=nginx state=reloaded
```

**`roles/webserver/templates/nginx.conf.j2`:**

```nginx
# TODO: Buat Jinja2 template
# Gunakan variabel dari defaults:
# server {
#     listen {{ nginx_port }};
#     server_name {{ nginx_server_name }};
#     root {{ nginx_root }};
#
#     location / {
#         try_files $uri $uri/ =404;
#     }
#
#     location /health {
#         access_log off;
#         return 200 'OK';
#     }
# }
```

**`roles/webserver/templates/index.html.j2`:**

```html
<!DOCTYPE html>
<html>
<head><title>{{ app_name }}</title></head>
<body>
  <h1>{{ app_name }}</h1>
  <p>Server: {{ nginx_server_name }}</p>
  <p>Port: {{ nginx_port }}</p>
  <p>Managed by Ansible</p>
  <p>Deployed at: {{ ansible_date_time.iso8601 }}</p>
</body>
</html>
```

Buat playbook yang menggunakan role:

```yaml
# playbooks/deploy-webserver.yml
---
- name: Deploy Webserver
  hosts: local
  become: true
  roles:
    - role: webserver
      vars:
        nginx_port: 8080
        nginx_server_name: devops.local
        app_name: "My DevOps Lab"
```

### Test

```bash
ansible-playbook playbooks/deploy-webserver.yml
curl http://localhost:8080
# Harus menampilkan custom HTML
```

### Kriteria Selesai

- [ ] Role structure lengkap (tasks, handlers, templates, defaults)
- [ ] Nginx terinstall dan serve custom page
- [ ] Handler restart hanya jalan ketika config berubah
- [ ] Variabel bisa di-override dari playbook

---

## Latihan 7.4 — Multi-Host: Docker sebagai Target

### Deskripsi

Buat Docker container yang bisa di-SSH sebagai simulasi multi-server.

### Persiapan

```bash
cd ~/devops-lab/ansible-labs

# Buat Docker image dengan SSH server
cat > Dockerfile.target << 'EOF'
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y openssh-server python3 sudo && \
    mkdir /run/sshd && \
    echo 'root:ansible' | chpasswd && \
    sed -i 's/#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config && \
    sed -i 's/#PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config
EXPOSE 22
CMD ["/usr/sbin/sshd", "-D"]
EOF

docker build -f Dockerfile.target -t ansible-target .

# Jalankan 2 container sebagai "server"
docker run -d --name web1 -p 2221:22 ansible-target
docker run -d --name web2 -p 2222:22 ansible-target

# Test SSH (password: ansible)
ssh -o StrictHostKeyChecking=no root@localhost -p 2221 hostname
ssh -o StrictHostKeyChecking=no root@localhost -p 2222 hostname
```

### Tugas

```bash
# 1. Update inventory
cat > inventory.ini << 'EOF'
[local]
localhost ansible_connection=local

[webservers]
web1 ansible_host=localhost ansible_port=2221 ansible_user=root ansible_password=ansible
web2 ansible_host=localhost ansible_port=2222 ansible_user=root ansible_password=ansible

[webservers:vars]
ansible_ssh_common_args='-o StrictHostKeyChecking=no'
EOF

# 2. Test koneksi ke semua webservers
ansible webservers -m ping

# 3. Buat playbook untuk setup webservers
cat > playbooks/setup-webservers.yml << 'EOF'
---
- name: Setup Web Servers
  hosts: webservers
  become: true
  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present
        update_cache: true

    - name: Start nginx
      service:
        name: nginx
        state: started

    - name: Deploy custom page
      copy:
        content: |
          <h1>Hello from {{ inventory_hostname }}</h1>
          <p>Managed by Ansible</p>
        dest: /var/www/html/index.html

    - name: Verify nginx is running
      shell: curl -s http://localhost
      register: result

    - name: Show result
      debug:
        msg: "{{ result.stdout }}"
EOF

# 4. Jalankan
ansible-playbook playbooks/setup-webservers.yml

# 5. Verifikasi dari host
curl http://localhost:2221   # Harus error (bukan port HTTP)
# Untuk verifikasi, exec ke container:
docker exec web1 curl -s http://localhost
docker exec web2 curl -s http://localhost
```

### Kriteria Selesai

- [ ] 2 Docker container berjalan sebagai SSH target
- [ ] Ansible bisa ping dan run playbook ke kedua container
- [ ] Nginx terinstall dan serving di kedua container
- [ ] Playbook idempotent (run ke-2 = `changed=0`)

---

## Latihan 7.5 — Ansible Vault

### Tugas

```bash
# 1. Buat file vault dengan password database
ansible-vault create secrets/db-credentials.yml
# Masukkan password vault (ingat ini!)
# Isi file:
# db_user: myapp
# db_password: SuperSecret123!
# db_name: production_db
# redis_password: RedisPass456!

# 2. Lihat isi file (terenkripsi)
cat secrets/db-credentials.yml

# 3. Edit file vault
ansible-vault edit secrets/db-credentials.yml

# 4. Buat playbook yang menggunakan vault
cat > playbooks/deploy-app-config.yml << 'EOF'
---
- name: Generate App Config from Vault
  hosts: local
  become: false
  vars_files:
    - ../secrets/db-credentials.yml
  tasks:
    - name: Generate .env file
      template:
        src: ../templates/env.j2
        dest: /tmp/app.env
        mode: '0600'

    - name: Show generated config (JANGAN lakukan ini di production!)
      debug:
        msg: "Config generated at /tmp/app.env"
EOF

# 5. Buat template
mkdir -p templates
cat > templates/env.j2 << 'EOF'
# Auto-generated by Ansible — DO NOT EDIT
DATABASE_URL=postgresql://{{ db_user }}:{{ db_password }}@db:5432/{{ db_name }}
REDIS_URL=redis://:{{ redis_password }}@redis:6379/0
NODE_ENV=production
EOF

# 6. Jalankan (perlu masukkan vault password)
ansible-playbook playbooks/deploy-app-config.yml --ask-vault-pass

# 7. Cek hasil
cat /tmp/app.env

# 8. Alternatif: simpan vault password di file (JANGAN commit file ini!)
echo "your-vault-password" > .vault-pass
echo ".vault-pass" >> .gitignore
ansible-playbook playbooks/deploy-app-config.yml --vault-password-file .vault-pass
```

### Kriteria Selesai

- [ ] File vault terenkripsi (cat menunjukkan ciphertext)
- [ ] Playbook bisa membaca vault dan generate config file
- [ ] Password vault TIDAK di-commit ke Git
- [ ] `.vault-pass` ada di `.gitignore`

---

## Checklist Akhir Modul 7

- [ ] Ansible terinstall dan bisa ping localhost
- [ ] Playbook `setup-dev.yml` idempotent
- [ ] Role `webserver` terstruktur dan berfungsi
- [ ] Multi-host (Docker containers) bisa dikelola Ansible
- [ ] Vault digunakan untuk secrets
- [ ] Semua file Ansible di-push ke GitHub (kecuali `.vault-pass`)
