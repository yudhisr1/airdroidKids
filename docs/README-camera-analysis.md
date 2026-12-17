# Indeks analisis kamera — AirDroid Kids 1.8.6.0

Dokumen ini menjadi pintu masuk untuk mempelajari hasil pemeriksaan APK yang diunggah. Semua dokumen di bawah berisi inventaris dan analisis statis; tidak ada kode proprietary AirDroid yang disalin.

## Dokumen

1. [Inventaris komponen kamera](camera-apk-inventory.md) — CameraX, WebRTC, resource kamera, dan batas kesimpulan awal.
2. [Pemindaian kamera lanjutan](camera-apk-deep-scan.md) — implementasi Camera1/2/X, event, lifecycle, dan library native.
3. [Analisis kualitas video](camera-video-quality-analysis.md) — petunjuk awal bitrate, FPS, resolusi, codec, dan encoder.
4. [Analisis mendalam kualitas video](camera-video-quality-deep-analysis.md) — string/simbol yang diperiksa langsung per DEX, dukungan encoder, adaptasi kualitas, statistik, dan hal yang belum terbukti.\n5. [Panduan belajar pipeline video](camera-video-learning-guide.md) — diagram alur umum, glosarium, cara membaca metrik, dan rencana pengujian.\n6. [Pemetaan kelas dan metode APK](camera-apk-callsite-mapping.md) — metadata kelas CameraX/WebRTC, kontrol capture, encoder hardware, event kamera aplikasi, dan batas call-flow.

## Identitas APK yang diperiksa

- Nama file: `AirDroid Kids_1.8.6.0.apk`
- Ukuran: sekitar 84 MiB
- SHA-256: `02a052bc9c7be6f290a0b16878454dd1ff1951cc58d591f55a92440948664b78`
- DEX: `classes.dex` sampai `classes8.dex` (8 file DEX)
- CameraX metadata: Camera2/Core/Lifecycle 1.4.2

## Batas analisis dan penggunaan

Pemeriksaan saat ini adalah analisis statis berbasis struktur APK dan string DEX. Ini dapat mengidentifikasi library, class, dan indikator fitur, tetapi tidak membuktikan call-flow, nilai konfigurasi runtime, atau perilaku server.

Jangan menyalin kode sumber, bytecode, library proprietary, kredensial, endpoint privat, atau protokol tertutup. Gunakan dokumen ini sebagai referensi untuk merancang implementasi baru memakai API Android dan WebRTC resmi serta mematuhi izin dan pembatasan sistem operasi.

## Status pekerjaan

- [x] Inventaris dependensi CameraX dan WebRTC.
- [x] Inventaris indikator capture dan switch kamera.
- [x] Inventaris indikator bitrate, FPS, resolusi, codec, encoder, dan statistik.\n- [x] Susun panduan belajar dan rencana pengujian berdasarkan temuan yang tersedia.
- [ ] Telusuri call-site aplikasi untuk memastikan konfigurasi remote camera yang benar-benar digunakan.
- [ ] Validasi dengan pengamatan runtime yang sah pada perangkat uji.
