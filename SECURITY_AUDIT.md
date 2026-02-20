# Laporan Audit Keamanan: Template Hotspot Mikhmon & Aplikasi Mikhmon

## Ringkasan Eksekutif
Audit ini mencakup analisis keamanan pada Template Hotspot ("New Hotspot 01") dan logika pembuatan kode voucher pada aplikasi Mikhmon (v3/v4 Alpha). Secara umum, template hotspot mengikuti standar keamanan MikroTik (CHAP), namun ditemukan kelemahan potensial pada entropi kode voucher yang dihasilkan oleh Mikhmon jika pengguna menggunakan pengaturan default yang lemah.

## 1. Analisis Template Hotspot (Frontend)
**Target**: `new-hotspot-01` (Template Login)

### a. Mekanisme Trial (Uji Coba)
*   **Temuan**: Template menggunakan mekanisme trial standar MikroTik: `$(link-login-only)?dst=...&username=T-$(mac-esc)`.
*   **Analisis**: Tidak ditemukan celah *client-side* untuk memanipulasi waktu trial atau melakukan *force login*. Keamanan sepenuhnya bergantung pada RouterOS (yang memvalidasi MAC address).
*   **Kesimpulan**: **Aman** (dari sisi template).

### b. Manipulasi Parameter (Rate Limit)
*   **Temuan**: Formulir login (`login.html`) hanya mengirimkan parameter standar (`username`, `password`, `dst`, `popup`).
*   **Analisis**: Tidak ditemukan *hidden input* seperti `rate-limit`, `limit-bytes-out`, atau parameter lain yang dapat dimanipulasi pengguna untuk mengubah profil bandwidth.
*   **Kesimpulan**: **Aman**.

### c. Enkripsi & Keamanan Kredensial
*   **Temuan**: Template menggunakan `md5.js` untuk enkripsi CHAP (Challenge-Handshake Authentication Protocol). Password dikirim dalam bentuk *hashed* (MD5 dari ID + Password + Challenge), bukan *cleartext*.
*   **Kesimpulan**: **Aman** (Sesuai standar MikroTik).

### d. Obfuscated JavaScript
*   **Temuan**: Terdapat skrip JS yang di-obfuscate di bagian bawah `login.html`.
*   **Analisis**: Skrip ini berfungsi untuk:
    *   Mengatur tampilan mode "Voucher" vs "Member".
    *   Melindungi *branding* / footer "Powered by...".
    *   Mencegah debugging (anti-debugger).
*   **Kesimpulan**: **Tidak Berbahaya**. Tidak ditemukan *backdoor* atau pengiriman data sensitif ke pihak ketiga.

### e. Walled Garden & Aset Eksternal
*   **Temuan**: Aset utama (CSS, JS, Gambar) dimuat secara lokal. `conf.js` memuat URL eksternal (`demo.mikhmon.online`) tetapi hanya sebagai referensi konfigurasi, bukan resource yang di-load otomatis yang membutuhkan Walled Garden berbahaya.
*   **Kesimpulan**: **Aman**.

---

## 2. Analisis Pembuatan Voucher (Backend Mikhmon)
**Target**: Mikhmon v3 / Alpha v4 (`generateuser.php`, `func.php`)

### a. Algoritma Random Number Generator (RNG)
*   **Temuan**: Mikhmon menggunakan fungsi `rand()` bawaan PHP untuk menghasilkan kode voucher.
    *   Lokasi: `core/func.php` (fungsi `randN`, `randUC`, `randLC`).
    *   Implementasi: Iterasi sederhana mengambil karakter acak dari *charset* yang ditentukan.
*   **Analisis**:
    *   `rand()` (Linear Congruential Generator pada PHP lama, atau Mersenne Twister pada PHP 7+) **bukan** merupakan *Cryptographically Secure Pseudo-Random Number Generator (CSPRNG)*.
    *   Secara teoritis, urutan kode bisa diprediksi jika penyerang mengetahui *seed* atau mengamati cukup banyak sampel berurutan.

### b. Entropi & Brute Force
*   **Temuan**: Pengguna dapat membuat voucher dengan panjang karakter pendek (misal: 3-4 digit) dan karakter angka saja.
*   **Risiko**:
    *   Voucher 4 digit angka hanya memiliki 10.000 kombinasi (atau kurang jika charset dibatasi, misal `23456789` = 8^4 = 4096 kombinasi).
    *   Serangan *Brute Force* sangat mudah dilakukan jika router tidak mengaktifkan `login-failure-delay`.
*   **Rekomendasi**: Disarankan menggunakan kombinasi Huruf + Angka dengan panjang minimal 6 karakter untuk keamanan yang memadai.

---

## Kesimpulan Akhir
*   **Template Hotspot**: Tidak memiliki celah keamanan kritikal.
*   **Mikhmon Voucher Generator**: Menggunakan fungsi random yang lemah (`rand()`), namun risiko utama terletak pada konfigurasi pengguna (panjang voucher yang terlalu pendek).

**Saran Perbaikan**:
1.  Gunakan `random_int()` (PHP 7+) sebagai pengganti `rand()` untuk pembuatan kode voucher yang lebih aman secara kriptografi.
2.  Hindari penggunaan voucher pendek (< 5 karakter) dengan charset angka saja.
