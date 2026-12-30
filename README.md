# Lensaku — Proyek Android Lengkap (Kamera GPS, Video, Scan PDF, 25 Folder + Kamera Utama)

## Yang sudah dilengkapi di v2
- **Konfigurasi Gradle lengkap:** `settings.gradle.kts`, `build.gradle.kts`, `gradle.properties`, dan `app/build.gradle.kts`.
- **UI Jetpack Compose (`MainActivity.kt`):**
  - Layar beranda menampilkan tombol **Kamera Utama (`00_KAMERA_UTAMA`)** dan grid **25 folder desa (`01`–`25`)**.
  - Ketuk folder langsung membuka kamera dengan folder tujuan terkunci.
- **Kamera Foto & Video (`CameraX`):**
  - Foto otomatis masuk ke `Pictures/Lensaku_Desa/<KODE_NAMA>/Foto_GPS` dan tampil di Galeri.
  - Video otomatis masuk ke `Movies/Lensaku_Desa/<KODE_NAMA>/Video_GPS` dan tampil di Galeri.
- **Lokasi GPS (`GpsHelper.kt`):** mengambil koordinat, akurasi, dan timestamp WIB.
- **Scanner Dokumen ke PDF (`ML Kit Document Scanner`):** otomatis menyimpan PDF ke `Documents/Lensaku_Desa/<KODE_NAMA>/Dokumen_PDF`.
- **Build APK otomatis:** `.github/workflows/build-apk.yml` untuk mengompilasi `app-debug.apk` di GitHub Actions.

## Cara pasang ikon Lensaku & build APK
1. Buka folder `Lensaku_Complete` di **Android Studio**.
2. Klik kanan folder **`app` -> New -> Image Asset**, lalu pilih file ikon `12444.png` Anda.
3. Pilih **Build -> Build Bundle(s) / APK(s) -> Build APK(s)** untuk menghasilkan `app-debug.apk` (atau unggah ke GitHub lalu jalankan tab **Actions -> Build Lensaku APK**).
