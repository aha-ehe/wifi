# Laporan Analisis: Walled Garden & DNS Tunneling

## 1. Identifikasi Aset & Domain Eksternal
Berdasarkan analisis kode sumber pada repositori `new-hotspot-01` (Template Login), ditemukan fakta-fakta berikut:

*   **Aset Lokal (Aman)**: Semua aset penting untuk tampilan halaman login (`login.html`) dimuat secara lokal:
    *   CSS: `css/style.css`
    *   Gambar: `img/user.svg`, `img/password.svg`, `img/voucher.svg` (SVG inline atau file lokal)
    *   Script: `md5.js`, `conf.js`
*   **Domain Eksternal**:
    *   Hanya ditemukan satu referensi domain eksternal pada file `conf.js` dan `README.md`:
        ```javascript
        url : "https://demo.mikhmon.online"
        ```
    *   **Penting**: Domain ini hanya berupa variabel konfigurasi (string). Tidak ada kode JavaScript atau HTML yang secara otomatis melakukan *request* (seperti `fetch`, `img src`, atau `script src`) ke domain ini pada saat halaman login dimuat.

## 2. Risiko Walled Garden Bypass
Karena template ini **tidak membutuhkan** koneksi internet untuk memuat aset (font, gambar, library JS), maka:

*   **Rekomendasi Utama**: **JANGAN menambahkan domain apapun ke Walled Garden** untuk keperluan template ini. Template ini didesain untuk bekerja 100% offline (lokal di router).
*   **Skenario Risiko (User Error)**:
    *   Jika administrator secara keliru memasukkan `*.mikhmon.online` atau `demo.mikhmon.online` ke Walled Garden karena melihatnya di file config, maka pengguna yang belum login bisa mengakses situs tersebut.
    *   Namun, karena situs tersebut adalah situs demo aplikasi, risiko yang timbul hanyalah akses gratis ke situs tersebut, bukan akses internet penuh (kecuali situs tersebut memiliki celah open proxy, yang tidak ditemukan pada audit ini).

## 3. Analisis DNS Tunneling
*   **Port 53 / DNS Request**: Tidak ditemukan skrip pada `login.html` atau file `.js` terkait yang memicu request DNS yang tidak wajar atau mencoba melakukan komunikasi data melalui port 53.
*   **Potensi Celah**: Risiko DNS Tunneling (misalnya menggunakan *Iodine* atau *DNSTunnel*) biasanya terjadi jika administrator mengizinkan request DNS (UDP 53) dari klien ke server DNS publik (seperti 8.8.8.8) tanpa filter.
*   **Hubungan dengan Template**: Template ini **aman**. Template ini tidak memprovokasi atau meminta administrator untuk membuka port DNS ke internet.

## 4. Kesimpulan
Template `new-hotspot-01` ini sangat aman dari sisi arsitektur *frontend* karena:
1.  **Zero Dependency**: Tidak bergantung pada CDN (Google Fonts, Cloudflare, Bootstrap CDN, dll).
2.  **No Walled Garden Needed**: Tidak memerlukan pengecualian firewall (Walled Garden) agar tampil sempurna.

**Saran Konfigurasi MikroTik:**
*   Pastikan "Walled Garden" kosong atau hanya berisi domain yang benar-benar esensial (seperti situs perusahaan sendiri jika perlu).
*   Blokir akses DNS ke luar (drop traffic port 53 dari user hotspot ke internet) dan paksa user menggunakan DNS router MikroTik itu sendiri.

Audit selesai. Tidak ditemukan indikasi *backdoor* atau kebutuhan akses server luar yang mencurigakan.
