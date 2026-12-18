# Catatan - Sinkronisasi Catatan antar Device (VM ke Mac)

## Tujuan
Memastikan catatan DBA yang dibuat di VM (via Hermes) sinkron dengan Obsidian di lokal Mac.

## Langkah-langkah Sinkronisasi (Git)

### 1. Di Laptop Mac Anda
- Instal **Git** (jika belum ada).
- Buka terminal di Mac, lalu jalankan:
  ```bash
  cd ~/Documents/  # Atau folder tempat kamu menyimpan Vault
  git clone git@github.com:fakhri-zw/my-notes.git
  ```
- Buka aplikasi **Obsidian**.
- Pilih **Open folder as vault** dan pilih folder `my-notes` yang baru saja di-*clone*.

### 2. Cara Kerja Sinkronisasi
- **Saat saya menambah/mengubah catatan di VM**:
  - Saya akan otomatis melakukan `git push` ke GitHub.
- **Untuk melihat perubahan di Mac**:
  - Buka terminal di folder `my-notes` di Mac, lalu jalankan:
    ```bash
    git pull
    ```
  - Obsidian di Mac akan otomatis memperbarui tampilan catatan.

### 3. Tips
- Jika Anda menggunakan **GitHub Desktop** di Mac, Anda tidak perlu menggunakan terminal. Cukup klik tombol **Fetch/Pull** di aplikasi tersebut untuk mendapatkan update terbaru dari VM.
- Selalu simpan semua catatan di dalam folder `my-notes` agar ter-backup secara otomatis ke GitHub.
