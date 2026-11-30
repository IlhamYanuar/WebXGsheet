# WebXGsheet
cara membuat website permintaan persediaan barang yang simple dan interaktif, integrasikan website tersebut dengan Google sheet.
Untuk membuat website permintaan persediaan barang yang interaktif, ringan, gratis, dan langsung terhubung ke Google Sheets tanpa perlu menyewa server/hosting backend, pendekatan terbaik adalah menggunakan HTML/CSS/JS (Hosted di GitHub Pages / Vercel / Netlify) sebagai antarmuka (frontend) dan Google Apps Script (Web App) sebagai jembatan penyimpanan data ke Google Sheets.

Tahap 1: Menyiapkan Database di Google Sheets
1. Buat Google Spreadsheet baru di Google Drive Anda, beri nama misalnya: "Database Permintaan Barang".
2. Ubah nama sheet pertama (di bagian bawah) menjadi "Permintaan".

Tahap 2: Membuat API Jembatan dengan Google Apps Script
1. Ekstensi (Extensions) > Apps Script. Hapus semua kode bawaan di editor "(function myFunction()...)" lalu buat API dengan ekstensi (.JS)
2. Klik ikon Simpan (Save) (Ctrl+S), beri nama proyek misalnya API Permintaan Barang
3. Klik tombol Terapkan (Deploy) di kanan atas > Deployment baru (New deployment).
4. Isi konfigurasi berikut: Deskripsi: Versi 1 | Jalankan sebagai (Execute as): Saya (Me) | yang memiliki akses (Who has access): Siapa saja (Anyone) (Wajib dipilih agar pemohon bisa mengirim data tanpa harus login akun Google Anda).
5. Klik Terapkan (Deploy). Jika muncul peringatan izin akses, klik Izinkan akses (Authorize access) > pilih akun Google Anda > klik Lanjutan (Advanced) > Buka API Permintaan Barang (tidak aman) > Izinkan (Allow).
6. Salin URL Aplikasi Web (Web App URL) yang muncul (berakhiran /exec). Simpan URL ini untuk dimasukkan ke kode website pada Tahap 3.

Tahap 3: Membuat Kode Website (index.html)

Tahap 4: Menghubungkan & Meng-online-kan Website (Gratis)
1. pada <script>
    // GANTI URL DI BAWAH INI DENGAN URL WEB APP GOOGLE APPS SCRIPT ANDA
    const SCRIPT_URL = "PASTE_URL_WEB_APP_APPS_SCRIPT_ANDA_DI_SINI"; // pada PASTE_URL_WEB_APP_APPS_SCRIPT_ANDA_DI_SINI salin URL yg berakhiran ".../exec"
    ...
    </script>
2. Ganti teks di dalam tanda kutip dengan URL Web App yang Anda salin dari Tahap 2, lalu simpan file (Ctrl+S).
3. Uji Coba Lokal: Klik dua kali file index.html untuk membukanya di browser (Chrome/Edge). Coba isi formulir dan klik Kirim Permintaan Barang. Periksa Google Sheets Anda—data beserta timestamp akan langsung masuk secara real-time.
