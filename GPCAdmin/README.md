# GPC Admin Android

Aplikasi Android WebView untuk panel pengelola Gowa Photography Club.

## URL backend
https://www.gowaphotographyclub.com/admin/index.php

## Fitur
- Session/cookie login tetap tersimpan di WebView.
- Upload file dari pemilih file Android.
- Unduh PDF/dokumen melalui DownloadManager.
- Tautan eksternal (WhatsApp, telepon, email, browser) dibuka lewat aplikasi terkait.
- HTTPS only dan mixed-content diblokir.
- Error koneksi dan retry.

## Build
Gunakan Android Studio terbaru atau Gradle 8.13 + AGP 8.13.2, compileSdk 36.
Jalankan `gradle assembleDebug` atau `./gradlew assembleDebug` jika wrapper tersedia.

## Build otomatis di GitHub Actions
Workflow `.github/workflows/build-apk.yml` sudah disertakan. Push project ke repository GitHub, lalu jalankan workflow **Build GPC Admin APK**. Artifact bernama **GPC-Admin-APK** berisi APK debug yang dapat dipasang di Android.
