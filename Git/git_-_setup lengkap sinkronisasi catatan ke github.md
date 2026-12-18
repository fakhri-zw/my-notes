# Catatan - Setup Lengkap Sinkronisasi Catatan Hermes ke GitHub

## Tujuan
Menghubungkan repositori catatan di VPS dengan GitHub untuk backup otomatis dan akses multi-device.

## 1. Setup SSH Key (Identitas ke GitHub)
Jika belum ada kunci SSH:
```bash
ssh-keygen -t <key_type> -C "your-comment" -N "" -f ~/.ssh/your_key_name
cat ~/.ssh/your_key_name.pub
```
- Copy output tersebut, buka [GitHub Settings SSH](https://github.com/settings/ssh/new), dan **Add SSH Key**.
- Ganti `<key_type>` dengan algoritma yang diinginkan (misal: `ed25519`, `rsa`), dan `your_key_name` dengan nama file yang Anda inginkan.

## 2. Test Koneksi
Pastikan koneksi sukses tanpa password:
```bash
ssh -T git@github.com
```
*Hasil yang benar: "Hi [username]! You've successfully authenticated..."*

## 3. Inisialisasi Repositori
```bash
cd /home/opc/fakhrizw-notes
git init
git config user.name "Fakhri"
git config user.email "your-email@example.com"
git remote add origin git@github.com:fakhri-zw/my-notes.git
```

## 4. Konfigurasi Sinkronisasi Otomatis
### A. Skrip Sync
Simpan sebagai `/home/opc/scripts/sync_notes.sh`:
```bash
#!/bin/bash
cd /home/opc/fakhrizw-notes
# Cek apakah ada perubahan
if [ -n "$(git status --porcelain)" ]; then
    git add .
    git commit -m "Auto-sync: $(date '+%Y-%m-%d %H:%M:%S')"
    git push origin master
fi
```
Beri izin eksekusi:
```bash
chmod +x /home/opc/scripts/sync_notes.sh
```

### B. Otomasi dengan Cron
Jalankan `crontab -e` dan tambahkan baris ini (setiap jam):
```bash
0 * * * * /home/opc/scripts/sync_notes.sh >> /home/opc/logs/sync_notes.log 2>&1
```

## 5. Sinkronisasi Awal
Lakukan *push* manual pertama kali:
```bash
git add .
git commit -m "Initial automated sync setup"
git push -u origin master
```
