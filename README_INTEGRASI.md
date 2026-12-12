# Jamal Jepret — Paket Integrasi Forecasting

Paket ini adalah overlay integrasi untuk source code aplikasi yang kamu unggah, bukan salinan penuh aplikasi.

## Isi
- `backend/`: FastAPI, training script, seed historical daily data, dan dua model Gradient Boosting hasil training.
- `frontend_patch/`: service TypeScript, komponen kartu forecasting, dan panduan pemasangan pada Dashboard Admin.

## Keputusan model
Gradient Boosting Regressor digunakan untuk:
1. `revenue_realized_idr`
2. `transaction_count`

Model dilatih ulang dari 671 transaksi yang sudah digabungkan dan kalender 2026-10-17 sampai 2026-12-04. Karena ada tanggal kosong, hanya 24 baris harian per target yang memiliki target serta seluruh fitur lag/rolling yang lengkap yang digunakan untuk training.

## Smoke test
- Python source berhasil dikompilasi.
- Kedua file model berhasil dimuat.
- Inference rekursif tujuh hari untuk kedua target berhasil dijalankan pada data historis seed.
- Ini belum membuktikan koneksi ke Supabase aktual atau deployment API; hal tersebut memerlukan konfigurasi proyek Supabase milikmu dan menjalankan backend di lingkunganmu.

## Penting
1. Jangan memasukkan `SUPABASE_SERVICE_ROLE_KEY` ke Expo.
2. Jangan commit `.env`.
3. Endpoint hanya mengizinkan role `admin` setelah memvalidasi Supabase access token.
4. Periksa bahwa kolom tabel `transactions` di Supabase cocok dengan query: `id`, `rental_date`, `total`, `payment_status`; `profiles` memiliki `id`, `role`.
5. Seed historical data berasal dari dataset gabungan sebelumnya. Data Supabase live akan menggantikan agregat pada tanggal yang memiliki transaksi aplikasi untuk menghindari double count.
6. Untuk pendapatan live hanya `payment_status = 'Lunas'` yang dihitung. Jumlah transaksi menghitung semua transaksi.
7. Model ini adalah kandidat awal; performa harus dipantau karena data training masih terbatas.
