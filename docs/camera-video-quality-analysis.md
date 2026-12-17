# Analisis kualitas dan kelancaran video — APK AirDroid Kids 1.8.6.0

Dokumen ini merangkum indikator tambahan yang ditemukan melalui pemindaian string DEX dan library native APK. Ini bukan hasil pembacaan lengkap call-flow aplikasi. Keberadaan nama class/simbol membuktikan komponen tersedia di paket, tetapi tidak otomatis membuktikan semuanya dipakai pada sesi remote camera.

## 1. Indikator adaptasi bitrate dan frame rate

Pada komponen WebRTC ditemukan simbol:
- `BitrateAdjuster`
- `BaseBitrateAdjuster`
- `DynamicBitrateAdjuster`
- `FramerateBitrateAdjuster`
- `adjustedBitrate`
- `targetBitrateBps`
- `minBitrateBps`
- `maxBitrateBps`
- `startBitrate`
- `onAvailableBitrate`
- `updateBitrate`
- `targetFramerateFps`
- `maxFramerate`
- `setFpsReduction`
- `applyFpsReduction`

Makna teknis: paket WebRTC memiliki mekanisme untuk menyesuaikan laju data dan frame rate. Belum diketahui nilai awal, batas minimum/maksimum, atau apakah pengaturan tersebut diubah oleh kode aplikasi AirDroid.

## 2. Indikator adaptasi resolusi dan kualitas

Simbol yang ditemukan:
- `FrameAdaptationParameters`
- `createFrameAdaptationParameters`
- `scaleResolutionDownBy`
- `scaleWidth`
- `scaleHeight`
- `cropAndScale`
- `cropAndScaleI420`
- `MAINTAIN_FRAMERATE`
- `MAINTAIN_RESOLUTION`
- `DegradationPreference`
- `getScalingSettings`
- `getScalingSettingsLow`
- `getScalingSettingsHigh`
- `getResolutionBitrateLimits`
- `ResolutionBitrateLimits`

Makna teknis: WebRTC yang dibundel mendukung penyesuaian ukuran frame dan kebijakan trade-off antara mempertahankan frame rate atau resolusi. Belum ditemukan bukti konfigurasi aplikasi yang memilih salah satu kebijakan tersebut.

## 3. Indikator hardware encoder dan codec

Simbol yang ditemukan:
- `HardwareVideoEncoderFactory`
- `HardwareVideoEncoder`
- `MediaCodecVideoEncoder`
- `SoftwareVideoEncoderFactory`
- `VideoEncoderFallback`
- `isHardwareEncoder`
- `findHwEncoder`
- `supportedHardwareCodecs`
- `H264`, `VP8`, `VP9`
- `VIDEO_CODEC_H264`, `VIDEO_CODEC_VP8`, `VIDEO_CODEC_VP9`
- `enableH264HighProfile`
- `disableH264HwCodec`, `disableVp8HwCodec`, `disableVp9HwCodec`

Ada pula string untuk dukungan encoder/decoder hardware H.264, VP8, dan VP9 serta fallback software. Ini menunjukkan stack WebRTC memuat jalur pemilihan codec dan encoder perangkat keras; belum membuktikan codec mana yang dinegosiasikan atau digunakan pada perangkat tertentu.

## 4. Pemrosesan frame

Indikator:
- `YuvConverter`
- `YuvHelper`
- `YuvUploader`
- `textureToYuv`
- `rgbToYuvBylibyuv`
- `processDataByYUV`
- `nativeCropAndScaleI420`
- JNI `YuvUtils_rgbToYuvWidthScaleBylibyuv`

Ini menunjukkan dukungan konversi dan penskalaan frame video, termasuk jalur YUV. Keberadaan komponen ini tidak membuktikan bahwa semua frame remote camera melewati setiap fungsi tersebut.

## 5. Apa yang belum ditemukan

Pemindaian ini belum mengungkap nilai konfigurasi aktual yang digunakan AirDroid, misalnya:
- resolusi capture dan resolusi kirim yang dipilih;
- FPS target dan FPS minimum;
- bitrate awal, minimum, maksimum, dan perubahan bitrate saat jaringan melemah;
- codec prioritas dalam negosiasi SDP;
- apakah hardware encoder selalu diprioritaskan atau hanya fallback;
- kebijakan `DegradationPreference` yang benar-benar dipilih;
- ambang perubahan resolusi/FPS;
- konfigurasi jitter buffer, packet-loss resilience, dan congestion control di level aplikasi.

## 6. Kesimpulan yang aman

Ada bukti kuat bahwa APK membawa stack WebRTC dengan dukungan penyesuaian bitrate, frame rate, resolusi, pemilihan hardware encoder, beberapa codec video, serta pemrosesan YUV. Ini adalah kandidat mekanisme yang relevan untuk video yang jernih dan lancar.

Tetapi belum ada bukti cukup untuk menyatakan bahwa inilah konfigurasi spesifik AirDroid yang menghasilkan kualitas tertentu. Untuk mengetahuinya perlu menelusuri call-site dan nilai konfigurasi aplikasi, bukan hanya nama simbol library.

## 7. Prinsip implementasi mandiri

Untuk aplikasi kita, uji secara terukur:
1. Gunakan hardware encoder yang kompatibel bila tersedia, dengan fallback yang aman.
2. Negosiasikan codec yang didukung kedua perangkat.
3. Terapkan adaptasi bitrate berdasarkan bandwidth yang tersedia.
4. Turunkan resolusi atau FPS secara terkontrol ketika jaringan/perangkat tidak sanggup, lalu pulihkan bertahap.
5. Catat statistik sender/receiver: bitrate aktual, FPS encode/decode, frame drop, RTT, packet loss, dan resolusi aktual.
6. Ukur kualitas pada perangkat dan jaringan nyata; jangan menyalin angka yang belum terbukti dari APK.

Standar WebRTC menjelaskan bahwa bitrate, frame rate, dan resolusi dapat dibatasi/diadaptasi sesuai kapasitas jaringan dan kemampuan endpoint. Lihat W3C WebRTC: https://www.w3.org/TR/webrtc/ dan IETF RFC 8834: https://www.rfc-editor.org/rfc/rfc8834.html.
