# Penelusuran lanjutan APK: kelas kamera, kontrol capture, dan batas call-flow

## Identitas sumber yang diperiksa

- Berkas: `AirDroid Kids_1.8.6.0.apk`
- SHA-256: `02a052bc9c7be6f290a0b16878454dd1ff1951cc58d591f55a92440948664b78`
- Ukuran: 87,425,000 byte
- DEX: `classes.dex` sampai `classes8.dex`
- Metode: pemeriksaan struktur ZIP APK, tabel class/method DEX, source-file metadata, dan string DEX.
- Sifat analisis: statis. Tidak menjalankan aplikasi, tidak mengamati trafik, dan tidak mengklaim hasil tracing runtime.

Hash APK cocok dengan hash yang tercatat pada indeks penelitian sebelumnya. Jadi berkas yang diunggah ulang ini sama dengan APK yang sebelumnya diinventarisasi.

## 1. Temuan baru: metadata kelas WebRTC dapat dipetakan, bukan hanya string

Di `classes8.dex`, class descriptor dan metadata source-file menunjukkan kelas WebRTC berikut benar-benar dikemas dalam APK:

- `org.webrtc.CameraXCapturer`
- `org.webrtc.CameraXEnumerator`
- `org.webrtc.CameraXSession`
- `org.webrtc.Camera2Capturer`, `Camera2Enumerator`, `Camera2Session`
- `org.webrtc.Camera1Capturer`, `Camera1Enumerator`, `Camera1Session`
- `org.webrtc.CameraCapturer`
- `org.webrtc.CameraVideoCapturer`

Ini lebih kuat daripada sekadar menemukan kata "CameraX" dalam string: class-class tersebut ada sebagai definisi kelas dalam DEX. Namun belum membuktikan backend mana yang dipilih oleh alur aplikasi ketika Remote Camera digunakan.

## 2. Metode penting pada kelas kamera

### CameraXCapturer

Metadata method yang ditemukan:
- `createCameraSession`
- `getCurrentCamera` / `setCurrentCamera`
- `getZoomRatio` / `setZoomRatio`
- `getExposureRange` / `getExposureIndex` / `setExposureIndex`
- `requestFocus`
- `openCameraFlashLight`
- `isLogicalMultiCameraSupported`

Makna yang aman: implementasi CameraX yang dibundel menyediakan jalur untuk membuat sesi kamera dan mengakses kontrol zoom, exposure, fokus, flash, serta pemeriksaan dukungan logical multi-camera. Belum terbukti semua kontrol itu dipakai UI Remote Camera.

### CameraXSession

Metadata method yang ditemukan:
- `obtainCameraConfiguration`
- `findCamera`
- `findCaptureFormat`
- `findStabilizationMode`
- `applyCameraSettings`
- `openCamera`
- `start`
- `stop` / `stopInternal`
- `getFrameOrientation`
- `isCameraFrontFacing`

Ini memberi petunjuk lebih konkret tentang area yang patut dipelajari: pemilihan kamera, format capture, stabilisasi, penerapan pengaturan kamera, orientasi frame, serta lifecycle start/stop. Metadata nama metode belum memberi nilai resolusi/FPS yang dipilih atau urutan pemanggilan dari kode aplikasi.

### CameraCapturer

Metadata method yang ditemukan:
- `initialize`
- `createCameraSession` / `createSessionInternal`
- `startCapture`
- `stopCapture`
- `changeCaptureFormat`
- `switchCamera` / `switchCameraInternal`
- `pauseCapture`
- `dispose`
- `isCamera2` / `isCameraX`
- `setZoomRatio`, `setExposureIndex`, `requestFocus`, `openCameraFlashLight`

Ini menunjukkan API umum untuk mengelola capture dan pergantian kamera ada pada library. Ini bukan bukti bahwa aplikasi mengizinkan kamera dimulai dari background atau mengabaikan aturan Android.

## 3. Temuan baru: jalur hardware encoder

Metadata method kelas `HardwareVideoEncoder`:
- `initEncode` / `initEncodeInternal`
- `encode`
- `encodeByteBuffer`
- `encodeTextureBuffer`
- `setRates`
- `setRateAllocation`
- `updateBitrate`
- `getScalingSettings`
- `getImplementationName`
- `release`

Metadata method kelas `HardwareVideoEncoderFactory`:
- `getSupportedCodecs`
- `createEncoder`
- `findCodecForType`
- `createBitrateAdjuster`
- pemeriksaan dukungan hardware H.264, VP8, VP9, dan H.264 High Profile.

Interpretasi: library menyertakan jalur MediaCodec hardware encoder dan factory untuk memeriksa codec yang tersedia. Ini relevan untuk efisiensi CPU, tetapi keberadaan class tidak membuktikan encoder hardware selalu terpilih pada HP tertentu.

## 4. Temuan baru: penyesuaian bitrate

Metadata kelas:
- `DynamicBitrateAdjuster`: `setTargets`, `reportEncodedFrame`, `getAdjustedBitrateBps`, `getBitrateAdjustmentScale`.
- `FramerateBitrateAdjuster`: `setTargets`.
- `HardwareVideoEncoder`: `setRates`, `updateBitrate`.

Ini menunjukkan jalur implementasi library untuk menerima target dan memperbarui bitrate. Belum ada bukti nilai target yang disetel aplikasi atau bahwa mekanisme ini aktif dalam sesi Remote Camera.

## 5. Temuan baru: kelas event aplikasi dan obfuscation

Di `classes6.dex`, source-file metadata menghubungkan event kamera ke class descriptor berikut:
- `Lo9/d;` — `CameraCreatedEvent.java`
- `Lo9/e;` — `CameraDestroyEvent.java`
- `Lo9/f;` — `CameraFlashCloseEvent.java`
- `Lo9/g;` — `CameraFlashOpenEvent.java`
- `Lo9/h;` — `CameraOrientationEvent.java`

Method yang tampak pada event-event tersebut terutama constructor dan `name`. Class descriptor aplikasi ini diobfuscate, sehingga nama package/class asli tidak tersedia dari metadata yang terlihat.

String aplikasi lain yang ditemukan dalam DEX yang sama:
- `REMOTE_CAMERA`
- `remote_camera.real_time_connection`
- `WEBRTC_FPS_UPLOAD`
- `groupPermissionRemoteCamera`
- `KID_TD_ACTION_INIT_FLOW_PERMISSION_PAGE_CLICK_CAMERA`
- `KID_TD_ACTION_PERMISSIONS_CAMERA_SWITCH`

Nama-nama ini mengindikasikan label/telemetri/izin terkait fitur kamera, tetapi tidak mengungkap isi payload, protokol, atau alur pemanggilan.

## 6. Kenapa call-flow Remote Camera belum dapat dipastikan?

APK memiliki banyak class aplikasi yang descriptor-nya disamarkan (contoh `Lo9/d;`), sementara library WebRTC di `classes8.dex` mempertahankan nama class yang mudah dikenali. Menemukan library dan event tidak sama dengan menemukan jalur pemanggilan lengkap dari perintah remote hingga kamera mulai capture.

Untuk membuktikan call-flow dibutuhkan dekompilasi/analisis instruksi metode dan pemetaan referensi antar-class. Pemeriksaan saat ini belum menyelesaikan tahap tersebut. Jangan menyimpulkan:
- bahwa `ThirdPartChannelManager` pasti merupakan pengendali kamera hanya karena namanya berkaitan dengan channel;
- bahwa ada foreground service khusus kamera;
- bahwa perintah remote dapat membuka kamera saat background;
- bahwa ada mekanisme khusus untuk menghindari batas Android;
- bahwa nilai bitrate/FPS/resolusi tertentu dipakai AirDroid.

## 7. Kesimpulan praktis untuk mempelajari kualitas video

Bagian paling bernilai yang sudah terpetakan untuk studi mandiri adalah:
1. `CameraXSession.findCaptureFormat` dan `applyCameraSettings` — area pemilihan format dan pengaturan capture.
2. `CameraCapturer.startCapture/changeCaptureFormat/stopCapture` — lifecycle dan perubahan format capture.
3. `HardwareVideoEncoderFactory.getSupportedCodecs/createEncoder` — pemilihan encoder yang kompatibel.
4. `HardwareVideoEncoder.setRates/updateBitrate` — jalur pengaturan laju data.
5. `DynamicBitrateAdjuster.setTargets/reportEncodedFrame` — mekanisme adaptasi bitrate.
6. WebRTC Stats — untuk mengukur hasil aktual, bukan menebak dari nama kelas.

Untuk aplikasi baru, gunakan dokumentasi Android dan WebRTC resmi serta implementasi sendiri. Jangan menyalin bytecode, kode proprietary, library vendor, kredensial, endpoint privat, atau protokol tertutup dari APK.

## 8. Rujukan publik

- CameraX: https://developer.android.com/media/camera/camerax
- Camera2: https://developer.android.com/reference/android/hardware/camera2/package-summary
- MediaCodec: https://developer.android.com/reference/android/media/MediaCodec
- WebRTC: https://webrtc.org/
- WebRTC Stats: https://www.w3.org/TR/webrtc-stats/
