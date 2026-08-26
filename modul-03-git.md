# Modul 3 — Version Control: Git

> **Durasi:** 1 Minggu | **Environment:** WSL2 Ubuntu + GitHub
> **Prasyarat:** Modul 1–2 selesai, punya akun GitHub

---

## Objektif

Setelah menyelesaikan modul ini, kamu mampu:

1. Menggunakan Git untuk daily workflow (add, commit, push, pull)
2. Bekerja dengan branch, merge, dan resolve conflict
3. Menulis commit message yang konvensional
4. Membuat Pull Request dan melakukan review
5. Menggunakan Git hooks untuk automasi

---

## Latihan 3.1 — Git Basics & GitHub Setup

### Persiapan

```bash
# Install git (biasanya sudah ada di WSL)
sudo apt install git -y

# Konfigurasi identitas
git config --global user.name "Nama Kamu"
git config --global user.email "email@kamu.com"
git config --global init.defaultBranch main

# Setup SSH key untuk GitHub
ssh-keygen -t ed25519 -C "email@kamu.com"
# Tekan Enter untuk semua prompt (default path, no passphrase untuk latihan)

# Tampilkan public key — copy ini ke GitHub Settings > SSH Keys
cat ~/.ssh/id_ed25519.pub

# Test koneksi
ssh -T git@github.com
# Harus muncul: "Hi username! You've successfully authenticated..."
```

### Tugas

```bash
# A. Buat repo di GitHub bernama "devops-lab" (via browser)
# Pilih: Public, TANPA README (biar init dari lokal)

# B. Init repo lokal dan hubungkan ke GitHub
cd ~/devops-lab
git init
git remote add origin git@github.com:USERNAME/devops-lab.git

# C. Buat README.md
cat > README.md << 'EOF'
# DevOps Lab

Repository latihan Junior DevOps Engineer.

## Struktur
- `scripts/` — Bash & Python automation scripts
- `configs/` — Configuration files
- `docs/` — Dokumentasi & catatan belajar
- `logs/` — Sample log files (gitignored)

## Progress
- [ ] Modul 1: Linux & CLI
- [ ] Modul 2: Networking
- [ ] Modul 3: Git
EOF

# D. Buat .gitignore
cat > .gitignore << 'EOF'
# Logs
*.log
logs/

# Environment
.env
.env.*

# Python
__pycache__/
*.pyc
*.pyo
venv/

# Node
node_modules/

# Archives
*.tar.gz
*.zip

# OS
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
EOF

# E. First commit dan push
git add README.md .gitignore
git commit -m "feat: initial project setup with README and gitignore"
git push -u origin main

# F. Verifikasi di GitHub — repo harus ada isinya
```

### Kriteria Selesai

- [ ] SSH key terhubung ke GitHub
- [ ] Repo `devops-lab` ada di GitHub dengan README dan .gitignore
- [ ] Commit message menggunakan format conventional (`feat:`, `fix:`, `docs:`)

---

## Latihan 3.2 — Branching & Pull Request

### Deskripsi

Simulasikan workflow branching: buat feature branch, kerjakan perubahan, buat PR, dan merge.

### Tugas

```bash
# A. Buat feature branch
git checkout -b feature/add-scripts

# B. Pindahkan script dari modul sebelumnya ke repo
cp ~/devops-lab/scripts/cleanup.sh scripts/
cp ~/devops-lab/scripts/sysinfo.sh scripts/
# Jika belum ada, buat script sederhana:
cat > scripts/hello.sh << 'SCRIPT'
#!/bin/bash
echo "Hello from DevOps Lab!"
echo "Date: $(date)"
echo "User: $(whoami)"
echo "Host: $(hostname)"
SCRIPT
chmod +x scripts/hello.sh

# C. Commit dengan pesan yang baik
git add scripts/
git commit -m "feat(scripts): add automation scripts from module 1

- cleanup.sh: auto-delete old log files
- sysinfo.sh: display system information
- hello.sh: simple greeting script"

# D. Push branch ke GitHub
git push -u origin feature/add-scripts

# E. Buat Pull Request di GitHub (via browser)
# - Title: "feat: add automation scripts"
# - Description: jelaskan apa yang ditambahkan
# - Review sendiri: lihat diff, pastikan tidak ada file yang tidak perlu

# F. Merge PR di GitHub (via browser)
# Pilih "Squash and merge" atau "Create a merge commit"

# G. Update lokal
git checkout main
git pull origin main

# H. Hapus branch yang sudah di-merge
git branch -d feature/add-scripts
git push origin --delete feature/add-scripts
```

### Kriteria Selesai

- [ ] Feature branch dibuat, di-push, PR dibuat, dan di-merge
- [ ] Branch lokal dan remote yang sudah merged dihapus
- [ ] `main` branch sudah up-to-date

---

## Latihan 3.3 — Merge Conflict Resolution

### Deskripsi

Simulasikan merge conflict dan selesaikan secara manual.

### Tugas

```bash
# A. Buat file yang akan di-conflict-kan
cat > configs/app.conf << 'EOF'
[server]
host = localhost
port = 3000
debug = false

[database]
host = localhost
port = 5432
name = devops_db
EOF
git add configs/app.conf
git commit -m "feat(configs): add initial app configuration"
git push origin main

# B. Buat 2 branch dari main
git checkout -b feature/change-port
git checkout main
git checkout -b feature/change-db

# C. Di branch feature/change-port: ubah port server
git checkout feature/change-port
sed -i 's/port = 3000/port = 8080/' configs/app.conf
sed -i 's/debug = false/debug = true/' configs/app.conf
git add configs/app.conf
git commit -m "feat: change server port to 8080 and enable debug"

# D. Di branch feature/change-db: ubah port yang SAMA dan config DB
git checkout feature/change-db
sed -i 's/port = 3000/port = 9090/' configs/app.conf
sed -i 's/name = devops_db/name = production_db/' configs/app.conf
git add configs/app.conf
git commit -m "feat: change server port to 9090 and update db name"

# E. Merge branch pertama ke main (sukses, no conflict)
git checkout main
git merge feature/change-port
# Berhasil tanpa conflict

# F. Merge branch kedua ke main (CONFLICT!)
git merge feature/change-db
# CONFLICT pada configs/app.conf!

# G. Lihat status conflict
git status
# Buka file dan lihat conflict markers
cat configs/app.conf
# Kamu akan melihat:
# <<<<<<< HEAD
# port = 8080
# =======
# port = 9090
# >>>>>>> feature/change-db

# H. Resolve conflict secara manual
# Edit configs/app.conf — pilih value yang benar, hapus conflict markers
# Misalnya kamu putuskan pakai port 8080 dan db name production_db

# I. Setelah edit selesai:
git add configs/app.conf
git commit -m "merge: resolve conflict - keep port 8080, use production_db"
git push origin main
```

### Deliverable

Buat file `~/devops-lab/docs/git-conflict-notes.md`:

```markdown
# Git Merge Conflict — Catatan

## Apa yang terjadi?
- Branch A mengubah baris X menjadi...
- Branch B mengubah baris X yang SAMA menjadi...
- Saat merge, Git tidak tahu mana yang benar → CONFLICT

## Conflict markers
- `<<<<<<< HEAD` = versi di branch saat ini
- `=======` = pemisah
- `>>>>>>> branch-name` = versi dari branch yang di-merge

## Cara resolve
1. Buka file yang conflict
2. Hapus semua conflict markers
3. Pilih/gabungkan code yang benar
4. `git add` file tersebut
5. `git commit`

## Tips menghindari conflict
- ...
- ...
```

### Kriteria Selesai

- [ ] Conflict berhasil di-create dan di-resolve manual
- [ ] File `git-conflict-notes.md` ditulis dengan pemahaman sendiri
- [ ] Semua perubahan sudah di-push ke GitHub

---

## Latihan 3.4 — Git Hooks: Secret Detection

### Deskripsi

Buat pre-commit hook yang mencegah commit jika ada secret/password hardcoded.

### Tugas

```bash
# A. Buat pre-commit hook
cat > ~/devops-lab/.git/hooks/pre-commit << 'HOOK'
#!/bin/bash
# Pre-commit hook: block commits containing secrets

echo "🔍 Scanning for secrets..."

# Patterns to detect
PATTERNS=(
  "PASSWORD="
  "SECRET="
  "API_KEY="
  "ACCESS_KEY="
  "PRIVATE_KEY"
  "aws_secret"
  "-----BEGIN RSA"
  "-----BEGIN OPENSSH"
)

FOUND=0

for pattern in "${PATTERNS[@]}"; do
  # Cek hanya file yang di-stage (bukan seluruh repo)
  MATCHES=$(git diff --cached --name-only | xargs grep -l "$pattern" 2>/dev/null)
  if [ -n "$MATCHES" ]; then
    echo "⚠️  BLOCKED: Pattern '$pattern' ditemukan di:"
    echo "$MATCHES" | sed 's/^/   - /'
    FOUND=1
  fi
done

if [ $FOUND -eq 1 ]; then
  echo ""
  echo "❌ Commit ditolak! Hapus secrets dari file sebelum commit."
  echo "   Gunakan environment variables atau vault untuk secrets."
  exit 1
fi

echo "✅ No secrets found. Commit allowed."
exit 0
HOOK

# B. Beri execute permission
chmod +x ~/devops-lab/.git/hooks/pre-commit
```

```bash
# C. Test — buat file dengan secret (harus ditolak)
cat > configs/test-secret.conf << 'EOF'
APP_NAME=myapp
PASSWORD=supersecret123
DATABASE_URL=postgres://localhost/db
EOF

git add configs/test-secret.conf
git commit -m "test: this should be blocked"
# Seharusnya DITOLAK oleh hook

# D. Fix — hapus secret, gunakan placeholder
cat > configs/test-secret.conf << 'EOF'
APP_NAME=myapp
DATABASE_URL=postgres://localhost/db
# Secrets loaded from environment variables
EOF

git add configs/test-secret.conf
git commit -m "feat(configs): add app config (secrets from env vars)"
# Seharusnya BERHASIL
```

```bash
# E. Test lebih lanjut — file dengan API key (harus ditolak)
echo 'API_KEY=sk-1234567890abcdef' > configs/api.conf
git add configs/api.conf
git commit -m "test: api key detection"
# Harus DITOLAK

# F. Clean up test file
rm configs/api.conf configs/test-secret.conf
git checkout -- .
```

### Tantangan Bonus

Tambahkan fitur di hook:
- Cek ukuran file > 5MB (jangan commit file besar)
- Cek apakah ada file `.env` yang ter-stage

### Kriteria Selesai

- [ ] Pre-commit hook aktif dan berfungsi
- [ ] Commit dengan secret DITOLAK
- [ ] Commit tanpa secret DITERIMA
- [ ] Bisa menjelaskan cara kerja hook

---

## Latihan 3.5 — Git Daily Workflow Drill

### Deskripsi

Latihan workflow harian yang akan kamu pakai setiap hari kerja.

### Tugas — Lakukan secara berurutan

```bash
# Skenario: kamu mulai hari kerja

# 1. Pull perubahan terbaru
git checkout main
git pull origin main

# 2. Buat branch untuk task hari ini
git checkout -b feature/add-docs

# 3. Kerjakan task (buat/edit file)
mkdir -p docs
# Pindahkan semua .md dari ~/devops-lab/docs/ ke sini
cp ~/devops-lab/docs/*.md docs/ 2>/dev/null || true

# 4. Cek status
git status

# 5. Review perubahan sebelum commit
git diff

# 6. Stage file tertentu (bukan `git add .`)
git add docs/

# 7. Commit dengan pesan yang baik
git commit -m "docs: add documentation files from modules 1-2"

# 8. Kerjakan sesuatu lagi
echo "## Network Tools Cheatsheet" >> docs/networking-cheatsheet.md
echo "- ping: test connectivity" >> docs/networking-cheatsheet.md
echo "- dig: DNS lookup" >> docs/networking-cheatsheet.md
git add docs/networking-cheatsheet.md
git commit -m "docs: add networking tools cheatsheet"

# 9. Push branch
git push -u origin feature/add-docs

# 10. Buat PR di GitHub, review, merge

# 11. Update lokal
git checkout main
git pull origin main
git branch -d feature/add-docs

# 12. Cek log — pastikan history rapi
git log --oneline --graph -10
```

### Konvensi Commit Message

```
Format: <type>(<scope>): <description>

Types:
  feat     — fitur baru
  fix      — bug fix
  docs     — dokumentasi
  style    — formatting (bukan CSS)
  refactor — refactor code
  test     — tambah/perbaiki test
  chore    — maintenance task

Contoh:
  feat(scripts): add backup automation script
  fix(cleanup): handle empty log directory
  docs: update README with module progress
  chore: update .gitignore patterns
```

### Kriteria Selesai

- [ ] Workflow branch → commit → push → PR → merge lancar
- [ ] Commit message konsisten menggunakan conventional format
- [ ] `git log --oneline` menunjukkan history yang rapi dan bermakna

---

## Checklist Akhir Modul 3

- [ ] Git config (name, email, SSH key) sudah setup
- [ ] Repo `devops-lab` ada di GitHub dengan isi terstruktur
- [ ] Bisa branching, merge, dan resolve conflict
- [ ] Pre-commit hook aktif untuk secret detection
- [ ] Commit message menggunakan conventional commits
- [ ] Semua pekerjaan modul 1–3 sudah ter-push ke GitHub
