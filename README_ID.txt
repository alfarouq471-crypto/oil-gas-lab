OIL & GAS LABORATORY — by Amir Hasan
Paket proyek Android offline (source project), versi perbaikan 1.1.

Isi:
- app/src/main/assets/index.html : antarmuka pembaca offline
- content.json : arsip teks hasil ekstraksi PDF Final, dibagi per bab
- index.html : memuat database materi secara langsung agar tidak bergantung pada fetch file lokal WebView
- images/ : halaman dokumentasi fasilitas (lampiran)
- MainActivity.java : pembungkus Android WebView
- build.gradle / settings.gradle : konfigurasi Android Gradle

Cara membangun APK:
1. Buka folder proyek ini melalui Android Studio.
2. Pastikan Android SDK Platform 35 dan Android Gradle Plugin 8.7.3 tersedia.
3. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
4. APK debug biasanya berada di app/build/outputs/apk/debug/app-debug.apk.

Catatan:
- Lingkungan pembuatan saat ini tidak menyediakan Android SDK/Gradle, sehingga APK belum dapat dikompilasi di sini.
- Database materi sekarang dimuat langsung dari aset HTML (bukan fetch file://), untuk menghindari kegagalan pemuatan daftar materi pada Android WebView. Aplikasi menggunakan aset lokal; tidak membutuhkan koneksi internet saat dijalankan.
- Materi COQ F-2101 dan F-6101 ditampilkan sebagai satu kelompok sesuai ruang lingkup PDF.

Alternatif build APK melalui GitHub Actions (tanpa Android Studio di komputer lokal):
1. Buat repository GitHub baru.
2. Unggah seluruh isi folder proyek ini ke repository (termasuk folder .github).
3. Buka tab Actions, pilih workflow 'Build Android APK', lalu tekan 'Run workflow'.
4. Setelah workflow selesai dengan status sukses, buka hasil run dan unduh artifact 'OilGasLaboratory-debug-apk'.
5. Ekstrak ZIP artifact; file app-debug.apk dapat dipindahkan ke HP Android dan dipasang. Android mungkin meminta izin 'Install unknown apps'.

Build workflow membutuhkan akun GitHub dan koneksi internet. APK debug ditujukan untuk instalasi/pengujian; distribusi resmi sebaiknya memakai signing key release milik pemilik aplikasi.
