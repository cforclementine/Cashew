# Cashew. — Financial Bestie

Aplikasi web pencatat keuangan pribadi berbasis browser yang terhubung dengan [Supabase](https://supabase.com/) dan di-deploy di [Vercel](https://cashew-sigma.vercel.app/).

## Fitur Utama

* **Multi-Dompet & Saldo Real-Time:** Mengelola beberapa dompet (seperti rekening bank, e-wallet, dan tunai) dengan perhitungan saldo otomatis serta opsi menyembunyikan nominal (`🙈 Sembunyi` / `👁️ Tampil`).
* **Siklus Gajian & Budget 3 Kelompok:** Mendukung pengaturan tanggal gajian (`payday_date`) untuk menghitung periode anggaran aktif, sisa budget harian, serta progres pengeluaran berdasarkan kelompok **Kebutuhan**, **Keinginan**, dan **Tabungan**.
* **Catat Transaksi Manual & AI:** Mendukung input transaksi manual maupun pencatatan cepat melalui teks atau unggahan struk/dokumen menggunakan Supabase Edge Function (`ai-catat`).
* **Kalender Aktivitas & Riwayat Transaksi:** Menampilkan ringkasan pengeluaran harian dalam kalender bulanan serta daftar transaksi terbaru.
* **Autentikasi & Isolasi Data Pengguna:** Menggunakan Supabase Auth dan Row Level Security (RLS) agar data keuangan setiap pengguna terpisah dan terlindungi.

## Struktur Proyek

* `index.html` — Antarmuka aplikasi, *styling*, dan logika *frontend* utama.
* `config.js` — Konfigurasi URL dan *publishable key* Supabase untuk koneksi sisi klien.

## Cara Menjalankan Secara Lokal

1. *Clone* repositori ini:
   ```bash
   git clone [https://github.com/cforclementine/Cashew.git](https://github.com/cforclementine/Cashew.git)
