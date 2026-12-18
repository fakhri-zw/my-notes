# Catatan DBA - Oracle Autonomous Database

## Ringkasan Koneksi
- **Database:** Oracle ADB (GenesisDB)
- **Metode:** OCI Wallet (mTLS) via `sqlplus` & `python-oracledb`
- **Wallet Location:** `/home/opc/wallet`
- **Service Name:** `genesisdb_low`

## Langkah Troubleshooting yang Berhasil
1. Verifikasi koneksi TCP port 1522 menggunakan `curl -v telnet://...`.
2. Update `sqlnet.ora` dengan DIRECTORY yang tepat (`/home/opc/wallet`).
3. Instalasi `oracle-instantclient-basic` dan `sqlplus` versi 23ai.
4. Test login via `sqlplus ADMIN@genesisdb_low` (Berhasil).

## Status Bot Telegram
- Sedang dalam perbaikan MCP server untuk menyesuaikan kredensial dan wallet yang baru divalidasi.
