# Pemeriksaan lanjutan kualitas video — APK AirDroid Kids 1.8.6.0

Tanggal pemeriksaan: 2026-12-18
Sumber: APK yang diunggah pada percakapan ini.
Metode: inventaris isi ZIP APK dan pemindaian string DEX per file. Ini analisis statis; bukan tracing runtime dan bukan dekompilasi alur kontrol lengkap.

## Ringkasan penting

Pemeriksaan langsung menemukan bahwa kelas WebRTC berada di `classes8.dex`. Di sana terdapat indikator nyata untuk:
- penyesuaian bitrate: `BaseBitrateAdjuster`, `DynamicBitrateAdjuster`, `FramerateBitrateAdjuster`;
- pengaturan resolusi/FPS: `FrameAdaptationParameters`, `DegradationPreference`, `ScalingSettings`, `ResolutionBitrateLimits`;
- hardware dan software encoder/decoder;
- codec H.264, VP8, VP9;
- pengukuran statistik WebRTC;
- pemrosesan frame dan YUV.

Poin penting: temuan ini membuktikan library WebRTC yang dibundel memiliki kemampuan tersebut. Belum membuktikan nilai atau pilihan konfigurasi yang dipakai oleh alur remote camera AirDroid.

## 1. Indikator encoder dan bitrate

String/simbol yang ditemukan di `classes8.dex`:
- `BaseBitrateAdjuster`
- `DynamicBitrateAdjuster`
- `FramerateBitrateAdjuster`
- `BitrateAdjuster`
- `BitrateAllocation`
- `createBitrateAdjuster`
- `getAdjustedBitrateBps`
- `targetBitrateBps`
- `minBitrateBps`
- `maxBitrateBps`
- `minStartBitrateBps`
- `startBitrate`
- `onAvailableBitrate`
- `updateBitrate`
- `suspendBelowMinBitrate`
- `getSuspendBelowMinBitrate`

Terdapat juga indikator mekanisme koreksi bitrate:
- `BITRATE_ADJUSTMENT_FPS`
- `BITRATE_ADJUSTMENT_MAX_SCALE`
- `BITRATE_ADJUSTMENT_SEC`
- `BITRATE_ADJUSTMENT_STEPS`
- `BITRATE_CORRECTION_MAX_SCALE`
- `BITRATE_CORRECTION_SEC`
- `BITRATE_CORRECTION_STEPS`
- `TARGET_BITRATE_OVERSHOOT`

Interpretasi: WebRTC membawa mekanisme untuk menyesuaikan target bitrate dan mengoreksi perilaku encoder. Tidak ada nilai bitrate numerik aplikasi yang berhasil dipastikan dari pemindaian ini.

## 2. Indikator resolusi dan FPS

String/simbol:
- `FrameAdaptationParameters`
- `createFrameAdaptationParameters`
- `applyFrameAdaptationParameters`
- `DegradationPreference`
- `getDegradationPreference`
- `MAINTAIN_FRAMERATE`
- `MAINTAIN_FRAMERATE_AND_RESOLUTION`
- `getScalingSettings`
- `getScalingSettingsLow`
- `getScalingSettingsHigh`
- `getScalingSettingsOn`
- `ResolutionBitrateLimits`
- `getResolutionBitrateLimits`
- `targetFps`
- `targetFramerateFps`
- `maxFramerate`
- `setFpsReduction`
- `applyFpsReduction`
- `disableFpsReduction`
- `MAX_VIDEO_FRAMERATE`
- `DEFAULT_TARGET_FPS`
- `DEFAULT_FRAMERATE_FPS`

Ada pesan runtime internal seperti `Skipping frame rendering - fps reduction is active.` Ini menunjukkan dukungan pengurangan frame rate pada stack WebRTC, bukan bukti bahwa fitur itu aktif dalam setiap sesi.

## 3. Codec dan encoder perangkat keras

String/simbol:
- `HardwareVideoEncoderFactory`
- `HardwareVideoDecoderFactory`
- `SoftwareVideoEncoderFactory`
- `SoftwareVideoDecoderFactory`
- `MediaCodecVideoEncoder`
- `MediaCodecVideoDecoder`
- `isHardwareEncoder`
- `findHwEncoder`
- `supportedHardwareCodecs`
- `H.264 HW Encoder supported`
- `H.264 HW Decoder supported`
- `VP8 HW Encoder supported`
- `VP8 HW Decoder supported`
- `VP9 HW Encoder supported`
- `VP9 HW Decoder supported`
- `VideoEncoderFallback`

Ada juga indikator konfigurasi/pengecualian:
- `disableH264HwCodec`
- `disableVp8HwCodec`
- `disableVp9HwCodec`
- `disableVp8HwCodec`
- `disableVp9HwCodec`
- `H.264 High Profile HW Encoder supported.`
- `H.264 High Profile HW Decoder supported.`
- `H.264 encoding is disabled by application.`
- `VP8 encoding is disabled by application.`
- `VP9 encoding is disabled by application.`

Kesimpulan: stack berisi jalur hardware dan software serta beberapa codec. Belum diketahui codec yang dipilih saat remote camera berjalan pada perangkat tertentu. Pesan "encoding is disabled by application" merupakan string yang ada di library; bukan bukti bahwa AirDroid menonaktifkan codec tersebut.

## 4. Pemrosesan frame dan format gambar

Indikator:
- `YuvConverter`
- `YuvUploader`
- `YuvHelper`
- `VideoFrameDrawer`
- `VideoFrame$I420Buffer`
- `VideoFrame$TextureBuffer`
- `nativeCropAndScaleI420`
- `applyFrameAdaptationParameters`
- `SurfaceTextureHelper`
- `EglRenderer`

Library native yang benar-benar ada pada APK:
- `lib/arm64-v8a/libjingle_peerconnection_so.so`
- `lib/armeabi-v7a/libjingle_peerconnection_so.so`
- `lib/arm64-v8a/libyuv.so`
- `lib/armeabi-v7a/libyuv.so`
- `lib/arm64-v8a/libyuv_utils.so`
- `lib/armeabi-v7a/libyuv_utils.so`

Juga ada library native lain (`libdexprotector.so`, `libmmkv.so`, `libimage_processing_util_jni.so`, `libsurface_util_jni.so`, `libtensorflowlite_jni.so`) tetapi namanya saja tidak cukup untuk menyimpulkan bahwa library itu dipakai pada pipeline remote camera.

## 5. Statistik dan indikator diagnosis

DEX berisi:
- `StatsObserver`
- `StatsReport`
- `StatsReport$Value`
- `view_webrtc_stat`
- `webrtc_stat_content`
- `ic_webrtc_stat`

Ini menunjukkan adanya komponen statistik WebRTC dan resource tampilan statistik. Belum diketahui apakah layar statistik tersebut ditampilkan kepada pengguna, hanya untuk debugging, atau digunakan oleh log internal.

Untuk implementasi kita, statistik yang layak dicatat berdasarkan WebRTC Stats:
- `targetBitrate`
- `frameWidth`, `frameHeight`
- `framesPerSecond`
- `framesEncoded`
- `totalEncodeTime`
- `totalPacketSendDelay`
- `qualityLimitationReason`
- `packetsLost`, `jitter`
- `roundTripTime`
- `nackCount`, `pliCount`
- `encoderImplementation`

Spesifikasi W3C menjelaskan bahwa `targetBitrate`, ukuran frame, FPS, dan `qualityLimitationReason` dapat digunakan untuk memahami batas kualitas karena bandwidth atau CPU. Rujukan: https://www.w3.org/TR/webrtc-stats/

## 6. Temuan yang perlu dibedakan dari remote camera

Di `classes.dex` terdapat nama `videoBitRate`, `videoFrameWidth`, `videoFrameHeight`, dan `videoFrameRate`. Namun nama-nama ini dapat berasal dari komponen video lain di aplikasi; tanpa menelusuri class dan call-site, jangan menganggapnya sebagai parameter remote camera.

Di `classes3.dex` juga ada banyak string bitrate/FPS yang berasal dari komponen Media3/player. Jangan campurkan parameter pemutaran video dengan parameter pengiriman remote camera.

## 7. Versi CameraX yang terkonfirmasi dari metadata APK

- `androidx.camera:camera-camera2` — 1.4.2
- `androidx.camera:camera-core` — 1.4.2
- `androidx.camera:camera-lifecycle` — 1.4.2

## 8. Yang belum dapat disimpulkan

Belum ditemukan dengan kepastian memadai:
- resolusi capture/kirim yang benar-benar dipilih;
- target FPS aktual;
- nilai bitrate awal/minimum/maksimum;
- codec yang benar-benar dinegosiasikan pada sesi remote camera;
- apakah remote camera memakai hardware encoder pada setiap model HP;
- nilai `DegradationPreference` yang disetel aplikasi;
- konfigurasi jitter buffer, congestion control, dan strategi pemulihan jaringan;
- apakah statistik WebRTC dipakai untuk mengubah kualitas secara otomatis.

Untuk membuktikan hal tersebut diperlukan analisis hubungan kelas aplikasi dan call-site, atau pengamatan runtime yang sah pada perangkat dan akun yang berwenang. Nama simbol library saja tidak cukup.

## 9. Rekomendasi implementasi baru

Jangan menyalin DEX, kode proprietary, library vendor, endpoint privat, kredensial, atau protokol tertutup. Gunakan API Android dan WebRTC resmi untuk implementasi mandiri.

Buat telemetri di aplikasi kita untuk merekam statistik di bagian 5. Lakukan pengujian pada beberapa kondisi jaringan dan perangkat. Gunakan data tersebut untuk menentukan kapan menurunkan resolusi/FPS atau bitrate, dan kapan menaikkannya kembali secara bertahap.
