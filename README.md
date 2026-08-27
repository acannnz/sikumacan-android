# 🐅 Sikumacan (Sistem Keuangan Macan)

Sikumacan adalah aplikasi asisten pencatat keuangan pribadi cerdas berbasis Android dan Web. Aplikasi ini dirancang untuk mempermudah pencatatan pengeluaran dan pemasukan harian Anda secara otomatis menggunakan teknologi kecerdasan buatan (NLP) dan sinkronisasi tanda terima (invoice) digital.

---

## ✨ Fitur Utama

### 1. 📲 Widget Home Screen Pintar (Android Native)
Akses instan dari layar utama HP Android Anda tanpa perlu membuka aplikasi terlebih dahulu:
*   **Tombol Keluar (Pengeluaran)**: Membuka dialog cepat pencatatan pengeluaran.
*   **Tombol Masuk (Pemasukan)**: Membuka dialog cepat pencatatan pemasukan.
*   **Tombol Pintar AI**: Membuka input teks berbasis kecerdasan buatan.

### 2. 🧠 Smart AI NLP Parser (Input Kalimat Alami)
Cukup ketik satu kalimat alami seperti biasa, sistem AI offline kami akan mengekstrak informasi transaksi secara otomatis.
*   *Contoh Input:* `"pengeluaran uang 10rb di bca membeli soto"`
*   *Hasil Parsing AI:*
    *   **Tipe**: Pengeluaran
    *   **Nominal**: Rp10.000
    *   **Akun/Dompet**: BCA
    *   **Catatan**: Membeli soto
    *   **Kategori**: Makanan (Auto-detected!)

### 3. 📧 Sinkronisasi Otomatis Invoice Email (Gmail API)
Otomatisasi pembacaan invoice bukti transaksi yang masuk ke Gmail Anda:
*   **BCA**: Mendeteksi penarikan tunai dan otomatis mencatatnya sebagai transfer dana dari BCA ke Kas/Dompet Fisik.
*   **Mandiri**: Mendeteksi top-up dan otomatis memisahkan nominal utama dengan biaya admin secara akurat.
*   **Anti-Duplikasi**: Dilengkapi pelacakan ID pesan unik untuk mencegah transaksi tercatat ganda.

---

## 🚀 Cara Pemasangan di Android

1. Buka halaman **[Releases](https://github.com/GantiDenganUsernameAnda/sikumacan-app/releases)** di repositori ini.
2. Unduh berkas **`app-release.apk`** versi terbaru.
3. Pindahkan file APK tersebut ke memori penyimpanan HP Android Anda (jika mengunduh lewat PC).
4. Klik file APK tersebut di HP Anda untuk menginstal.
   * *Catatan: Jika muncul peringatan keamanan karena menginstal di luar Play Store, pilih opsi **"Izinkan dari sumber ini"** atau **"Tetap Instal"**.*
5. Buka aplikasi, masuk dengan Akun Google Anda, dan mulailah mengelola keuangan Anda dengan mudah!

---

## 🔒 Privasi & Keamanan Data

*   **Penyimpanan Cloud Aman**: Seluruh data transaksi Anda disimpan secara terenkripsi di database Firebase pribadi Anda.
*   **Otentikasi Google**: Proses login dan sinkronisasi Gmail menggunakan protokol resmi Google OAuth2 yang aman, sehingga data kredensial akun Anda tidak pernah disimpan oleh aplikasi.
