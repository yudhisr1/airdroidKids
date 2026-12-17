# Panduan belajar pipeline kamera real-time

Dokumen ini menjelaskan hubungan antar komponen yang relevan untuk memahami video kamera yang jernih, ringan, dan tidak tersendat. Ini adalah panduan konsep berdasarkan inventaris statis APK AirDroid Kids 1.8.6.0 dan dokumentasi publik Android/WebRTC. Diagram di bawah adalah arsitektur umum WebRTC, **bukan** call-flow AirDroid yang sudah terbukti.

## 1. Gambaran alur video

```text
Kamera Android
   |
   v
CameraX / Camera2 (capture frame)
   |
   v
Frame video (YUV atau texture)
   |
   v
Adaptasi frame (crop / scale / FPS)
   |
   v
Video encoder (hardware bila kompatibel, software sebagai fallback)
   |
   v
WebRTC sender (RTP/SRTP + congestion control)
   |
   v
Jaringan
   |
   v
WebRTC receiver -> decoder -> tampilan video
```

Inventaris APK menunjukkan keberadaan komponen CameraX, beberapa backend capturer WebRTC, pemrosesan YUV, encoder/decoder, dan statistik WebRTC. Namun hubungan persis antarkomponen dalam aplikasi AirDroid belum dibuktikan melalui penelusuran call-site.

## 2. Apa yang membuat video jernih dan lancar?

Kualitas adalah hasil keseimbangan beberapa faktor:

| Faktor | Jika terlalu rendah | Jika terlalu tinggi |
|---|---|---|
| Resolusi | Detail gambar hilang | Beban encoder dan jaringan meningkat |
| FPS | Gerakan terasa patah | Beban kamera, CPU/GPU, dan jaringan meningkat |
| Bitrate | Artefak kompresi terlihat | Jaringan penuh, antrean dan delay meningkat |
| Codec/encoder | Kompresi kurang efisien | Tidak semua perangkat mendukung profil/codec yang sama |
| Latensi jaringan | — | Video terlambat meski gambar tajam |
| Suhu/performa HP | Frame bisa terlambat saat perangkat sibuk | Panas dapat memicu throttling |

Tidak ada satu angka resolusi, FPS, atau bitrate yang terbaik untuk semua HP dan jaringan. Ukur hasil nyata pada perangkat target.

## 3. Istilah penting

- **Capture**: mengambil frame dari kamera.
- **YUV/I420**: format piksel yang umum dipakai pipeline video; konversi dan penyalinan berlebihan dapat membebani CPU/memori.
- **Texture**: jalur frame berbasis GPU/Surface; dapat mengurangi salinan CPU bila seluruh pipeline mendukungnya.
- **Encoder**: mengompresi frame menjadi bitstream video.
- **Hardware encoder**: encoder melalui MediaCodec/perangkat keras; sering lebih hemat CPU, tetapi dukungan dan kualitasnya bergantung perangkat.
- **Software encoder**: encoder di CPU; berguna sebagai fallback tetapi dapat lebih berat.
- **Bitrate**: banyaknya data video per detik.
- **FPS**: jumlah frame per detik.
- **RTT**: waktu perjalanan pulang-pergi paket jaringan.
- **Jitter**: variasi waktu kedatangan paket.
- **Packet loss**: paket yang hilang dalam perjalanan.
- **Congestion control**: mekanisme menyesuaikan pengiriman dengan kapasitas jaringan.
- **Degradation preference**: kebijakan trade-off saat sumber daya terbatas, misalnya mempertahankan FPS atau resolusi.
- **Fallback**: berpindah ke implementasi lain ketika jalur utama tidak tersedia/gagal.

## 4. Temuan APK dan tingkat kepastiannya

### Terlihat dalam inventaris APK
- Metadata CameraX Camera2/Core/Lifecycle versi 1.4.2.
- Nama kelas WebRTC seperti CameraX/Camera2/Camera1 capturer dan session.
- Simbol WebRTC untuk bitrate adjuster, frame adaptation, scaling, FPS reduction, encoder/decoder hardware dan software, H.264/VP8/VP9, YUV, dan statistik.
- Library native WebRTC dan libyuv untuk ABI arm64-v8a dan armeabi-v7a.

### Belum dibuktikan untuk sesi Remote Camera AirDroid
- Backend kamera yang benar-benar dipilih pada setiap perangkat.
- Resolusi capture dan resolusi kirim aktual.
- FPS aktual dan target FPS.
- Bitrate awal/minimum/maksimum serta respons saat jaringan berubah.
- Codec yang benar-benar dinegosiasikan.
- Apakah hardware encoder digunakan pada perangkat tertentu.
- Nilai DegradationPreference yang disetel aplikasi.
- Apakah statistik digunakan aplikasi untuk mengubah kualitas.
- Call-flow perintah remote camera, signaling, dan pemulihan sesi.

String dari library membuktikan kemampuan yang tersedia di paket, bukan bahwa aplikasi mengaktifkan setiap kemampuan.

## 5. Statistik yang sebaiknya dipelajari

Untuk implementasi baru, catat statistik sender dan receiver secara berkala:

| Statistik | Arti praktis |
|---|---|
| frameWidth / frameHeight | Resolusi video aktual |
| framesPerSecond | FPS aktual |
| framesEncoded / framesDecoded | Jumlah frame yang diproses |
| totalEncodeTime | Waktu total proses encoding |
| targetBitrate | Target bitrate yang diminta |
| bytesSent / bytesReceived | Data yang terkirim/diterima |
| packetsLost | Paket hilang |
| jitter | Variasi waktu kedatangan paket |
| roundTripTime | Perkiraan RTT |
| qualityLimitationReason | Alasan kualitas dibatasi, jika tersedia |
| encoderImplementation | Implementasi encoder yang dipakai, jika tersedia |

Cara membaca gejala:
- **Gambar pecah tetapi gerakan lancar**: periksa bitrate, packet loss, dan resolusi.
- **Gambar tajam tetapi gerakan patah**: periksa FPS, waktu encode/decode, frame drop, dan beban perangkat.
- **Video terlambat**: periksa RTT, jitter buffer, antrean pengiriman, dan kondisi jaringan.
- **Awalnya lancar lalu memburuk**: periksa perubahan jaringan, suhu, dan throttling perangkat.

Jangan mendiagnosis dari satu metrik saja; bandingkan beberapa metrik pada rentang waktu yang sama.

## 6. Rencana pengujian yang bisa diulang

1. Catat model HP, versi Android, kamera depan/belakang, dan kondisi baterai/suhu awal.
2. Uji jaringan Wi-Fi stabil terlebih dahulu, lalu jaringan dengan bandwidth lebih rendah dan latensi lebih tinggi.
3. Rekam resolusi, FPS, bitrate, RTT, jitter, packet loss, frame drop, serta penggunaan CPU dan suhu.
4. Ubah satu variabel pada satu waktu: resolusi, FPS, atau bitrate.
5. Ulangi tes dengan kondisi yang sama agar hasil dapat dibandingkan.
6. Uji perpindahan kamera dan pemulihan setelah koneksi putus secara terpisah.
7. Pilih konfigurasi berdasarkan hasil terukur, bukan asumsi atau angka yang belum ditemukan pada APK.

## 7. Urutan belajar yang disarankan

1. Pahami CameraX/Camera2 dan lifecycle kamera Android.
2. Pahami format frame YUV/texture dan biaya konversinya.
3. Pelajari MediaCodec dan perbedaan hardware/software encoder.
4. Pelajari dasar WebRTC: PeerConnection, SDP, ICE, RTP/SRTP, dan congestion control.
5. Pelajari WebRTC Statistics untuk menghubungkan gejala dengan metrik.
6. Baru kemudian rancang uji adaptasi bitrate, resolusi, dan FPS pada aplikasi sendiri.

## 8. Batas penggunaan dan sumber belajar

Gunakan API Android dan WebRTC resmi untuk implementasi baru. Jangan menyalin bytecode, kode sumber proprietary, library vendor, kredensial, endpoint privat, atau protokol tertutup dari APK.

Sumber publik:
- Android CameraX: https://developer.android.com/media/camera/camerax
- Android Camera2: https://developer.android.com/reference/android/hardware/camera2/package-summary
- Android MediaCodec: https://developer.android.com/reference/android/media/MediaCodec
- WebRTC: https://webrtc.org/
- WebRTC Statistics (W3C): https://www.w3.org/TR/webrtc-stats/
- WebRTC RTP Usage (RFC 8834): https://www.rfc-editor.org/rfc/rfc8834.html

## 9. Status pekerjaan berikutnya

Analisis statis yang sudah dicatat belum cukup untuk mengetahui konfigurasi aktual AirDroid. Pemeriksaan lanjutan memerlukan APK tersedia kembali untuk analisis langsung, lalu penelusuran call-site dan hubungan kelas aplikasi. Bila APK tidak tersedia, jangan mengarang hasil atau menyebut pemindaian baru telah dilakukan.
