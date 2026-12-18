# Catatan DBA - Enable ARCHIVELOG Mode

## Prasyarat
- Akses ke server database dengan user `oracle` (atau `opc` dengan akses `sudo`).
- Privilege `SYSDBA`.
- Pastikan ketersediaan space pada `FRA` (Fast Recovery Area) atau destinasi archivelog lainnya.

## Langkah-langkah Enable Archivelog

### 1. Cek Status Saat Ini
Jalankan di SQL*Plus:
```sql
archive log list;
```
Jika statusnya `No Archive Mode`, lanjutkan ke langkah berikutnya.

### 2. Tentukan Destinasi Archivelog (Opsional)
Jika belum diset, tentukan lokasi penyimpanan log:
```sql
ALTER SYSTEM SET db_recovery_file_dest_size = 20G SCOPE=BOTH;
ALTER SYSTEM SET db_recovery_file_dest = '/opt/oracle/oradata/recovery_area' SCOPE=BOTH;
```

### 3. Shutdown Database
Archivelog mode harus diubah saat database dalam keadaan `MOUNT`.
```sql
SHUTDOWN IMMEDIATE;
```

### 4. Startup Mount
```sql
STARTUP MOUNT;
```

### 5. Enable Archivelog
```sql
ALTER DATABASE ARCHIVELOG;
```

### 6. Buka Database
```sql
ALTER DATABASE OPEN;
```

### 7. Verifikasi Kembali
```sql
archive log list;
```

## Troubleshooting
- Jika database tidak bisa `OPEN`, cek alert log: `tail -f $ORACLE_BASE/diag/rdbms/.../trace/alert_*.log`.
- Pastikan `db_recovery_file_dest` tidak penuh.

---
*Catatan: Mengaktifkan Archivelog akan meningkatkan penggunaan disk karena redo log akan disalin. Pastikan monitoring disk berjalan.*
