# Otterium Kasir (APK)

Aplikasi kasir dan keuangan untuk Otterium Perfume Refill Store.
Semua data tersimpan di HP (offline). Backup lewat file JSON di menu Setelan.

## Cara mendapatkan file APK (sekali saja, gratis)

GitHub akan membangun APK untukmu secara otomatis.

1. Buat akun di https://github.com (gratis), lalu buat repository baru bernama `otterium-kasir` (pilih Private).
2. Ekstrak file ZIP ini. Di halaman repository pilih **Add file > Upload files**, lalu tarik SEMUA isi folder hasil ekstrak
   (termasuk folder `.github`, `www`, `resources`) ke halaman itu, lalu klik **Commit changes**.
   Paling mudah dikerjakan dari laptop/PC. Dari HP, buka Chrome lalu pilih "Situs desktop".
3. Buka tab **Actions**. Proses "Build APK" jalan sendiri, tunggu sekitar 5 sampai 10 menit sampai ada tanda centang hijau.
   Kalau tidak jalan sendiri: Actions > Build APK > Run workflow.
4. Buka tab **Releases** (kolom kanan halaman utama repository). Unduh file `Otterium-Kasir.apk`.
5. Buka file itu di HP Android, izinkan "Instal dari sumber ini" kalau diminta, lalu pasang.

## Versi 1.7: sinkronisasi dua HP, pelanggan, dan loyalty card

Data toko tersimpan di Firebase (gratis, paket Spark) dan tampil sama di semua HP yang masuk dengan akun yang sama.
Aplikasi tetap bisa dipakai tanpa internet. Perubahan terkirim sendiri saat online lagi.

Pengaturan sekali saja di https://console.firebase.google.com (proyek `otterperfume-e35e9`):

1. **Authentication > Sign-in method**: aktifkan Email/Password. Di tab **Users** buat akun untuk owner dan partner.
2. **Firestore Database**: sudah dibuat. Buka tab **Rules**, hapus isinya, tempel isi file `firestore.rules` (ganti dua email dengan email owner dan partner), lalu **Publish**.
   Tanpa langkah ini data TIDAK terlindungi dan aplikasi akan menampilkan "Sinkron bermasalah".
3. **Authentication > Settings > User actions**: matikan "Enable create (sign-up)" supaya orang lain tidak bisa mendaftar sendiri.
4. Kalau memakai situs web, di **Authentication > Settings > Authorized domains** tambahkan alamat situsmu (misalnya `namamu.github.io` atau `namamu.pages.dev`).

Pertama kali membuka aplikasi, masuk dengan email dan kata sandi tadi. HP kedua yang baru akan langsung mengambil semua data dari cloud.

### Situs web gratis (opsional)

Folder `www` adalah situs lengkap. Dua cara gratis:

- **Cloudflare Pages** (repository boleh Private): buat proyek dari repository GitHub ini. Build command:
  `npm install --no-save firebase@10.14.1 && mkdir -p www/fb && cp node_modules/firebase/firebase-app-compat.js node_modules/firebase/firebase-auth-compat.js node_modules/firebase/firebase-firestore-compat.js www/fb/`
  dan Build output directory: `www`. Alamatnya berbentuk `namaproyek.pages.dev`.
- **GitHub Pages** (repository harus Public): pindahkan `extras/pages.yml` ke `.github/workflows/pages.yml`, lalu Settings > Pages > Source: GitHub Actions.
  Kalau repository dijadikan Public, file kunci tanda tangan `resources/debug.keystore` ikut terlihat. Sebaiknya pakai Cloudflare Pages saja.

Di Chrome HP, buka alamat situsnya lalu pilih "Tambahkan ke layar utama" supaya terpasang seperti aplikasi.

## Memperbarui aplikasi

Ganti `www/index.html` (dan `.github/workflows/build-apk.yml`, `www/sw.js`, `www/manifest.webmanifest`, `www/icon-*.png` kalau ikut berubah) di GitHub lewat Upload files, commit, dan tunggu build selesai. Versi aplikasi terlihat di bawah nama toko (misalnya v1.5).
APK baru bisa dipasang di atas yang lama dan datamu tetap ada, karena kunci tanda tangan `resources/debug.keystore` tetap sama.
Jangan hapus file itu. Tetap backup JSON sebelum memperbarui.

## Isi project

- `www/index.html`: seluruh aplikasi
- `www/sw.js`, `www/manifest.webmanifest`, `www/icon-*.png`: agar versi web bisa dipasang dan jalan offline
- `firestore.rules`: aturan keamanan database (ditempel di Firebase)
- `extras/pages.yml`: opsional, untuk GitHub Pages
- `resources/`: ikon, layar pembuka, kunci tanda tangan
- `.github/workflows/build-apk.yml`: resep build APK otomatis

## Memulihkan data dari versi lama

Di layar awal aplikasi yang baru dipasang, ketuk "Pulihkan dari file backup (JSON)". Backup dari versi 1.2 dan 1.3 bisa dipakai. Di aplikasi yang sudah berisi data, pakai Setelan > Pulihkan dari file.
