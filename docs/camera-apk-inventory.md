# AirDroid Kids 1.8.6.0 — inventaris komponen kamera

Dokumen ini adalah inventaris metadata dan indikator teknis yang ditemukan dari APK yang diberikan untuk keperluan analisis kompatibilitas dan implementasi mandiri.

## Batas penggunaan
Tidak ada kode sumber hasil dekompilasi, bytecode DEX, library native, atau aset proprietary AirDroid yang disalin ke repository ini. Nama kelas/library di bawah dicatat sebagai fakta teknis untuk membantu analisis; bukan izin untuk menyalin implementasinya.

## Komponen kamera yang terdeteksi

### AndroidX CameraX
- `androidx.camera:camera-camera2` — versi 1.4.2
- `androidx.camera:camera-core` — versi 1.4.2
- `androidx.camera:camera-lifecycle` — versi 1.4.2

### WebRTC
Indikator kelas/simbol yang ditemukan di DEX:
- `org.webrtc.CameraVideoCapturer`
- `org.webrtc.PeerConnectionFactory`
- `org.webrtc.VideoEncoderFactory`
- `org.webrtc.VideoDecoderFactory`
- `org.webrtc.HardwareVideoEncoderFactory`
- `org.webrtc.HardwareVideoDecoderFactory`
- `org.webrtc.SurfaceViewRenderer`
- `org.webrtc.SurfaceTextureHelper`
- `org.webrtc.CameraSession`
- `org.webrtc.CameraSession$Events`

Indikator teks/simbol tambahan:
- `switchCameraInternal`
- `Camera2`
- `CameraX`
- `Camera1`
- `remote_camera.real_time_connection`
- `libjingle_peerconnection_release`

### Sumber daya yang namanya terkait kamera/video
Nama entri yang terlihat di APK antara lain:
- `res/drawable/ic_camera.png`
- `res/drawable/add_camera.xml`
- `res/drawable/camera.xml`
- `res/raw/default_camera_thumb.png`
- `res/raw/default_video_camera.png`
- `res/layout/view_webrtc_stat.xml`
- `res/layout/webrtc_stat_content.xml`

Aset tersebut tidak disalin.

## Interpretasi yang dapat dipastikan
1. APK menyertakan dependensi CameraX Camera2, Core, dan Lifecycle versi 1.4.2.
2. APK menyertakan komponen WebRTC yang mencakup API pengambilan video kamera, peer connection, encoder/decoder, dan renderer.
3. Ada simbol terkait pergantian kamera (`switchCameraInternal`) serta penanda konfigurasi Camera1, Camera2, dan CameraX.
4. Temuan ini menunjukkan keberadaan komponen untuk pipeline kamera/video real-time, tetapi belum membuktikan urutan kerja aplikasi, mekanisme layanan latar belakang, protokol server, atau cara aplikasi memulai ulang sesi.

## Belum diverifikasi
- Izin kamera dan deklarasi service lengkap pada AndroidManifest.
- Kelas aplikasi milik vendor yang mengorkestrasi kamera.
- Alur signaling, autentikasi, dan protokol server.
- Perilaku saat aplikasi dihapus dari Recent Apps, force-stop, layar terkunci, atau perangkat reboot.
- Kebijakan Android yang digunakan untuk memulai kamera dari latar belakang.

## Arah implementasi mandiri
Untuk aplikasi kita, gunakan API Android/CameraX dan WebRTC resmi dengan kode baru. Implementasi harus mengikuti izin dan batasan lifecycle/background camera Android; jangan mengandalkan mekanisme yang melewati pembatasan platform.
