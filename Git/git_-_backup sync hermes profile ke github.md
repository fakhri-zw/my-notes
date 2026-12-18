# Catatan - Backup & Sync Hermes Profile ke GitHub

## Tujuan
Mem-backup seluruh konfigurasi Hermes (Skills, Memory, MCP Config, Cron Jobs, Prompts) agar bisa dipulihkan di VM baru tanpa perlu *training* ulang.

## Lokasi Data Hermes
Semua data profil tersimpan di:
```
/home/opc/.hermes/profiles/default/
```

## Isi Folder yang Penting
- `skills/` : Skill kustom & modifikasi skill bawaan.
- `memories/` : Memori jangka panjang (user profile, facts).
- `mcp/` : Konfigurasi MCP Server (seperti `oracle-mcp`).
- `cron/` : Jadwal tugas otomatis.
- `plugins/` : Plugin tambahan.

## Langkah Backup ke GitHub (Manual)

### 1. Buat Repository Private di GitHub
Nama rekomendasi: `hermes-profile-backup` (Private).

### 2. Inisialisasi Git di Folder Profil
Jalankan di VM:
```bash
cd /home/opc/.hermes/profiles/default
git init
git config user.name "Fakhri"
git config user.email "fakhrizw@gmail.com"

# Buat .gitignore agar file sensitif tidak ikut ter-upload
cat > .gitignore << 'EOF'
# Secrets & Keys
*.key
*.pem
*.crt
.env
secrets.yaml

# Cache & Logs
__pycache__/
*.log
cache/
*.sqlite
*.db

# OS
.DS_Store
Thumbs.db
EOF
```

### 3. Commit & Push Pertama
```bash
git add .
git commit -m "Initial backup of Hermes profile"
git remote add origin git@github.com:fakhri-zw/hermes-profile-backup.git
git push -u origin master
```

## Langkah Restore di VM Baru
1. Install Hermes Agent di VM baru.
2. Stop service Hermes (jika berjalan).
3. Clone repo:
   ```bash
   cd /home/opc/.hermes/profiles/
   mv default default.bak  # Backup profil default kosong
   git clone git@github.com:fakhri-zw/hermes-profile-backup.git default
   ```
4. Start Hermes. Semua skill, memory, dan MCP config akan langsung aktif.

## Catatan Keamanan
- Pastikan repo GitHub **Private**.
- File `.env` atau kredensial database **JANGAN** dimasukkan ke repo ini. Gunakan *secret manager* atau masukkan manual di VM baru.
- File `mcp/` mungkin berisi path absolut ke VM lama; periksa path tersebut setelah restore.

## Otomatisasi (Opsional)
Buat *cron job* di VM untuk `git commit -am "auto backup" && git push` setiap hari jam 02:00.
