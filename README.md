# JLab Tunnel

Aplikasi desktop ringan untuk Windows guna menjalankan **JupyterLab** di server remote melalui **SSH Tunnel** secara otomatis, tanpa perlu mengetik perintah di terminal.

<p align="center">
  <img src="image.png" alt="Tampilan JLab Tunnel" width="65%" />
</p>

## Fitur Utama

- **Sekali Klik Connect**: Otomatis mengecek sesi JupyterLab di server, menyalakan jika belum berjalan, lalu membuka SSH tunnel di port lokal (default `8890`).
- **Auto-Reconnect**: Jika koneksi tunnel terputus, aplikasi akan otomatis menyambung ulang dan memunculkan jendela ke depan agar langsung terlihat.
- **Deteksi Error Jelas**: Membedakan error karena **VPN belum nyala / server tidak terjangkau** atau **SSH Key belum terpasang**.
- **Test Connection & Install Key**: Tersedia tombol **Test Connection** dan **Install Key to Server** di menu **About** untuk cek koneksi serta memasang SSH public key ke server.
- **Buka Browser Default**: Otomatis membuka JupyterLab di browser default masing-masing user (bisa dimatikan lewat opsi *Auto-open browser* jika tab sudah terbuka).
- **Simpan Pengaturan**: Konfigurasi (`SSH User`, `SSH Host / IP`, `Remote Workspace Path`, `Port`) otomatis tersimpan di `jlab_config.json`.

## Cara Pakai

1. Download dan jalankan **`JLabTunnel.exe`** (tidak perlu install Python, langsung jalan di Windows 10/11).
2. Pastikan **VPN** sudah aktif (jika server berada di jaringan internal).
3. Isi form koneksi:
   - **SSH User**: username LDAP / SSH Anda
   - **SSH Host / IP**: IP atau hostname server SSH
   - **Remote Workspace Path**: folder workspace di server yang sudah memiliki `.venv` (contoh: `/data/...`)
   - **Local & Remote Port**: default `8890`
4. Jika baru pertama kali menggunakan SSH dari PC ini, buka menu **About ▾** → klik **Test Connection**. Jika SSH key belum terpasang, klik **Install Key to Server** lalu masukkan password SSH satu kali.
5. Klik **Connect**. Saat status berubah menjadi **Connected**, JupyterLab siap digunakan.

---
*zulfik@2026*
