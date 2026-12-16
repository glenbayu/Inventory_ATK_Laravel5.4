# Sistem Inventory & Permintaan ATK (Laravel 5.4)

Aplikasi web berbasis **Laravel 5.4** untuk mengelola stok Alat Tulis Kantor (ATK), pencatatan barang masuk/keluar, pengajuan permintaan barang oleh user, serta proses persetujuan berjenjang oleh admin.

## Fitur Utama

### Admin
- **Dashboard & Manajemen Stok:** Ringkasan stok barang serta fitur *restock* cepat.
- **Master Barang & User:** CRUD data item ATK dan pengelolaan akun pengguna berbasis role (`admin` / `user`).
- **Approval Transaksi:** Menyetujui (*approve*) atau menolak (*reject*) pengajuan permintaan ATK secara satuan maupun sekaligus (*approve all*).
- **Riwayat Stok:** Pelacakan riwayat barang masuk (*Stock In*) dan barang keluar (*Stock Out*).
- **Laporan & Ekspor:** Pembuatan laporan inventory dengan ekspor ke format **PDF** dan **Excel**.

### User
- **Dashboard Permintaan:** Memantau status pengajuan ATK pribadi.
- **Pengajuan Barang:** Formulir permintaan ATK yang langsung masuk ke antrean persetujuan admin.

## Tech Stack

- **Backend:** PHP, Laravel 5.4
- **Frontend:** Blade Templates, Bootstrap / CSS
- **Database:** MySQL / MariaDB (Eloquent ORM & Migrations)

## Menjalankan Secara Lokal

```bash
git clone https://github.com/glenbayu/Inventory_ATK_Laravel5.4.git
cd Inventory_ATK_Laravel5.4
composer install
cp .env.example .env
php artisan key:generate
# Sesuaikan konfigurasi DB_* di file .env
php artisan migrate --seed
php artisan serve
```
