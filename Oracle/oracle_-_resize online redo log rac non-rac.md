# Catatan DBA - Resize Online Redo Log

## Keterangan
- **Tujuan:** Mengubah ukuran (file size) redo log groups agar sesuai dengan beban kerja (misal: mengurangi log switch yang terlalu sering).
- **Syarat:** Harus dilakukan satu per satu per group. Group tidak boleh dalam status `CURRENT`.

## Langkah-langkah

### 1. Cek Status Redo Log
Jalankan query untuk melihat group dan status:
```sql
SELECT group#, status, size_mb, archived FROM v$log;
```

### 2. Tambahkan Group Baru dengan Ukuran Baru
Anda tidak bisa langsung mengubah ukuran file yang sudah ada. Anda harus membuat group baru dengan ukuran yang diinginkan terlebih dahulu.
```sql
ALTER DATABASE ADD LOGFILE GROUP 4 ('/path/to/redo04.log') SIZE 500M;
```

### 3. Switch Logfile
Paksa database untuk beralih ke group baru agar group lama bisa di-drop.
```sql
ALTER SYSTEM SWITCH LOGFILE;
```

### 4. Drop Group Lama
Setelah group lama berstatus `INACTIVE` dan sudah `ARCHIVED` (jika ARCHIVELOG mode aktif), hapus group tersebut:
```sql
ALTER DATABASE DROP LOGFILE GROUP 1;
```

### 5. Ulangi untuk Semua Group
Lakukan proses `ADD` -> `SWITCH` -> `DROP` untuk semua group redo log yang ingin diubah ukurannya.

## Catatan Khusus
- **RAC (Real Application Clusters):**
  - Pastikan Anda melakukan langkah di atas pada setiap *instance*.
  - Anda harus menambahkan group per instance dengan identifier yang benar:
    ```sql
    ALTER DATABASE ADD LOGFILE THREAD 1 GROUP 4 ('+DATA/redo04.log') SIZE 500M;
    ```
- **Kapasitas:** Pastikan *storage* mencukupi sebelum membuat logfile baru yang lebih besar.
- **Monitoring:** Gunakan `v$log` untuk memastikan status `INACTIVE` sebelum melakukan `DROP`.
