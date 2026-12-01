# EXAM CBT GUARD

Browser ujian Android yang aman dan minimalis untuk platform ujian berbasis web (Moodle, Google Form, dan lainnya). Dibuat dengan Kotlin, Jetpack Compose, dan Android WebView.

## Fitur
- Masukkan alamat ujian (HTTPS), lalu tekan **MULAI**.
- Penguncian layar (screen pinning): tombol Home dan Recents nonaktif selama ujian.
- Tombol Kembali dinonaktifkan selama ujian; keluar lewat tombol **Akhiri**.
- Hanya domain ujian (dan subdomainnya, misalnya halaman login SSO) yang dapat dibuka.
- Blokir screenshot dan perekaman layar, popup, akses file, dan konten campuran.

## Catatan
- Saat ujian dimulai, Android menampilkan konfirmasi "Sematkan layar / Screen pinned". Siswa harus menekan **Mulai/OK** agar Home dan Recents terkunci.
- Screen pinning dapat dilepas siswa dengan menahan tombol Kembali + Recents (atau gestur setara). Untuk penguncian penuh gunakan perangkat sekolah dengan mode kiosk (Device Owner).

## Build
Workflow `../.github/workflows/build-apk.yml` membangun proyek ini (Java 17, Gradle 8.13).
Hasil: `app/build/outputs/apk/debug/app-debug.apk`.

## Lisensi
Apache-2.0. Lihat `LICENSE`.
