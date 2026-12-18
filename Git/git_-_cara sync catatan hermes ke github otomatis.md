# Catatan - Sinkronisasi Otomatis Catatan Hermes ke GitHub

## Tujuan
Memastikan setiap catatan atau dokumentasi DBA yang dibuat oleh Hermes di VPS langsung tersinkronisasi ke repositori GitHub `my-notes` secara otomatis.

## Cara Kerja
Kita akan menggunakan skrip sederhana atau perintah `git` yang dijalankan setiap kali ada perubahan pada folder `/home/opc/fakhrizw-notes/`.

## Langkah-langkah Otomatisasi

### 1. Script Backup Sederhana
Simpan skrip ini sebagai `/home/opc/scripts/sync_notes.sh`:

```bash
#!/bin/bash
cd /home/opc/fakhrizw-notes
git add .
git commit -m "Auto-sync: $(date '+%Y-%m-%d %H:%M:%S')"
git push origin master
```

### 2. Beri Izin Eksekusi
```bash
chmod +x /home/opc/scripts/sync_notes.sh
```

### 3. Tambahkan ke Cron Job
Agar sinkronisasi berjalan otomatis, misalnya setiap 1 jam, edit *cron* (jalankan `crontab -e`):

```bash
0 * * * * /home/opc/scripts/sync_notes.sh >> /home/opc/logs/sync_notes.log 2>&1
```

## Alternatif: Manual via Hermes
Jika kamu tidak ingin menggunakan *cron*, kamu bisa meminta saya (Hermes) untuk melakukan *push* setiap kali kita selesai membuat catatan (seperti yang sudah kita lakukan sejauh ini).

## Monitoring
Jika ingin melihat apakah *sync* berjalan sukses:
```bash
tail -f /home/opc/logs/sync_notes.log
```

---
*Catatan: Pastikan SSH Key sudah terkonfigurasi dengan benar agar git tidak meminta password saat skrip berjalan otomatis.*
