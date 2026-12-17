# Pemeriksaan lanjutan APK AirDroid Kids 1.8.6.0 — indikator kamera

Dokumen tambahan ini mencatat hasil pemindaian lanjutan terhadap isi APK yang diunggah. Ini adalah inventaris nama kelas, simbol, resource, dan library; bukan hasil rekonstruksi alur aplikasi secara penuh.

## 1. Implementasi kamera WebRTC yang terdeteksi

Nama kelas/simbol yang tampak pada DEX:
- `org.webrtc.CameraXCapturer`
- `org.webrtc.CameraXEnumerator`
- `org.webrtc.CameraXSession`
- `org.webrtc.Camera2Capturer`
- `org.webrtc.Camera2Enumerator`
- `org.webrtc.Camera2Session`
- `org.webrtc.Camera1Capturer`
- `org.webrtc.Camera1Enumerator`
- `org.webrtc.Camera1Session`
- `org.webrtc.CameraVideoCapturer`
- `org.webrtc.CameraCapturer`
- `org.webrtc.CameraSession`
- `org.webrtc.CameraStatistics`
- `org.webrtc.SurfaceTextureHelper`

Ini menunjukkan APK memuat jalur implementasi WebRTC untuk beberapa backend kamera Android. Belum dapat dipastikan backend mana yang dipilih pada setiap perangkat atau kondisi.

## 2. Simbol terkait pengelolaan sesi kamera

Indikator yang ditemukan:
- `CameraSwitchHandler`
- `CameraEventsHandler`
- `CreateSessionCallback`
- `startCapture`
- `stopCapture`
- `switchCamera`
- `switchCameraInternal`
- `Camera opened`
- `Camera device successfully started`
- `Camera device closed`
- `Camera switch already in progress`
- `Camera failed to start within timeout`
- `Camera freezed`
- `Camera disconnected / evicted`

Nama-nama ini mendukung adanya pengelolaan lifecycle sesi, pergantian kamera, dan penanganan error pada lapisan WebRTC. String saja tidak menjelaskan kapan atau oleh siapa fungsi-fungsi itu dipanggil.

## 3. Event dan telemetri aplikasi yang terkait kamera

Indikator nama event/konstanta aplikasi:
- `CameraCreatedEvent`
- `CameraDestroyEvent`
- `CameraOrientationEvent`
- `InitWebRTCCameraEvent`
- `KID_TD_ACTION_INIT_FLOW_PERMISSION_PAGE_CLICK_CAMERA`
- `KID_TD_ACTION_PERMISSIONS_CAMERA_SWITCH`
- `KID_TD_ACTION_WARNING_FLOW_PERMISSION_PAGE_CLICK_CAMERA`
- `REMOTE_CAMERA`
- `remote_camera.real_time_connection`
- `WEBRTC_FPS_UPLOAD`
- `camera_created`
- `camera_destroy`
- `camera_orientation`
- `IsSupportSwithcAllCamera`
- `groupPermissionRemoteCamera`

Nama event ini mengindikasikan pencatatan pembuatan/penghentian kamera, orientasi, alur izin, kemampuan switch, dan metrik FPS. Arti bisnis dan pemicu persisnya belum diverifikasi.

## 4. Library native terkait pipeline video

Library yang ada pada APK:
- `libjingle_peerconnection_so.so` (arm64-v8a dan armeabi-v7a) — library native WebRTC/PeerConnection.
- `libyuv.so` (arm64-v8a dan armeabi-v7a) — utilitas pemrosesan/konversi frame video YUV.
- `libyuv_utils.so` (arm64-v8a dan armeabi-v7a) — utilitas native terkait YUV.

Library native lain juga ada, tetapi namanya tidak cukup untuk menyimpulkan keterkaitan langsung dengan remote camera sehingga tidak dimasukkan sebagai komponen kamera utama.

## 5. Resource UI terkait kamera/video

Selain resource yang tercatat pada inventaris awal, ditemukan:
- `res/drawable/ic_call_answer_video.xml`
- `res/drawable/ic_call_answer_video_low.xml`
- `res/drawable/ic_corner_video.xml`
- `res/drawable/ic_fm_video.xml`
- `res/drawable/ic_share_camera.xml`
- `res/drawable/ic_share_video.xml`
- `res/drawable/ic_webrtc_stat.xml`
- `res/drawable/webrtc_stat_rounded_background.xml`
- `res/layout/view_webrtc_stat.xml`
- `res/layout/webrtc_stat_content.xml`
- `res/raw/default_camera_thumb.png`
- `res/raw/default_video_camera.png`

Resource UI tidak disalin; hanya nama/path yang diinventarisasi.

## 6. Batas kesimpulan

Pemindaian ini belum membuktikan:
- apakah ada foreground service khusus remote camera dan bagaimana notifikasinya;
- bagaimana perintah remote camera diterima dan divalidasi;
- bagaimana signaling WebRTC, ICE, STUN/TURN, dan autentikasi server bekerja;
- apakah aplikasi dapat memulai kamera saat berada di background pada versi Android tertentu;
- apa yang terjadi setelah swipe dari Recent Apps, force-stop, reboot, atau layar terkunci;
- apakah terdapat mekanisme khusus vendor/perangkat.

String `MediaProjection` juga muncul pada DEX, tetapi kemunculannya sendiri tidak membuktikan bahwa fitur remote camera menggunakan screen capture. Jangan menganggapnya sebagai jalur kamera tanpa bukti call-flow.

## 7. Rekomendasi untuk implementasi kita

Bangun implementasi baru menggunakan CameraX/Camera2 dan WebRTC resmi. Pisahkan:
1. kanal kontrol/perintah yang tunduk pada aturan Android;
2. lifecycle sesi kamera yang hanya aktif ketika sistem mengizinkan;
3. signaling dan autentikasi yang kita rancang sendiri;
4. penanganan disconnect, timeout, pergantian kamera, dan pelepasan resource.

Jangan menyalin DEX, kode vendor, library proprietary, kredensial, endpoint privat, atau protokol tertutup dari APK. Patuhi izin dan pembatasan akses kamera Android.
