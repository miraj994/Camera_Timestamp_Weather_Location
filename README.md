# Camera Timestamp, Weather, Location

Aplikasi mobile berbasis **React Native (Expo SDK 58 + TypeScript)** untuk mengambil foto dan menempelkan informasi **tanggal & jam real-time**, **alamat lokasi + koordinat GPS**, serta **temperatur & kondisi cuaca** langsung ke hasil foto, lalu menyimpannya menjadi satu gambar utuh ke galeri perangkat.

---

## Preview Aplikasi

> **Catatan:** Tambahkan screenshot aplikasi secara manual ke folder `screenshots/` (misalnya `screenshots/camera.jpg` dan `screenshots/preview.jpg`), lalu hapus tanda komentar HTML di bawah ini.

<!--
| Tampilan Kamera & Overlay | Hasil Foto Ber-Watermark |
| :---: | :---: |
| ![Tampilan Kamera](./screenshots/camera.jpg) | ![Hasil Foto](./screenshots/preview.jpg) |
-->

---

## Unduh Aplikasi (Android)

[Unduh APK (GitHub Releases)](https://github.com/miraj994/Camera_Timestamp_Weather_Location/releases)

Setelah diunduh, buka file APK di HP dan izinkan **instal dari sumber tidak dikenal** jika diminta.

---

## Fitur Utama

- **Kamera Live & Switch Kamera**: Mengambil foto dengan kamera belakang atau depan menggunakan `expo-camera` (`CameraView`).
- **Timestamp Real-Time**: Menampilkan tanggal dan waktu lokal format Indonesia (`Intl.DateTimeFormat("id-ID")`) yang diperbarui setiap detik sebelum foto diambil.
- **Lokasi & Koordinat GPS**: Mengambil koordinat lintang/bujur (`expo-location`) dan melakukan *reverse geocoding* untuk menampilkan nama jalan, kecamatan, dan kota (dilengkapi fallback otomatis ke OpenStreetMap Nominatim jika layanan Geocoder bawaan Android tidak aktif).
- **Cuaca & Temperatur Otomatis**: Mengambil data suhu (`°C`) dan kode kondisi cuaca secara gratis tanpa API key dari **Open-Meteo**.
- **Simpan Foto Ber-Stamp ke Galeri**: Membungkus foto + kartu metadata di dalam container `View` lalu merendernya menjadi satu file gambar JPG utuh ke galeri menggunakan `react-native-view-shot` dan `expo-media-library`.

---

## Teknologi & Package yang Digunakan

- [Expo](https://expo.dev/) (`~58.1.3`) & TypeScript (`~6.0.3`)
- [React Native](https://reactnative.dev/) (`0.88.2`) & React (`19.3.0`)
- `expo-camera` — akses kamera & pengambilan foto
- `expo-location` — koordinat GPS & *reverse geocoding*
- `expo-media-library` — menyimpan hasil gambar ke galeri perangkat
- `react-native-view-shot` — menangkap tampilan foto + overlay stamp menjadi gambar
- `react-native-safe-area-context` — penyesuaian area aman layar (notch/status bar)
- [Open-Meteo API](https://open-meteo.com/) — data cuaca & suhu tanpa API key
- EAS Build untuk membuat file APK Android

---

## Cara Download & Menjalankan Aplikasi

### 1. Download Kode dari GitHub

- **Via Browser (ZIP):** Klik tombol **Code** → **Download ZIP** di halaman repositori GitHub ini, lalu ekstrak file ZIP tersebut.
- **Via Git Clone:**
  ```bash
  git clone https://github.com/miraj994/Camera_Timestamp_Weather_Location.git
  cd Camera_Timestamp_Weather_Location
  ```

### 2. Instalasi Dependensi

Pastikan [Node.js](https://nodejs.org/) (LTS) sudah terpasang, lalu jalankan:

```bash
npm install
```

### 3. Jalankan Aplikasi

```bash
npx expo start
```

- Scan QR code yang muncul di terminal menggunakan aplikasi **Expo Go** di perangkat Android/iOS fisik (disarankan menggunakan HP fisik agar fitur kamera, GPS, dan penyimpanan galeri bekerja optimal).
- Jika ingin membersihkan cache Metro bundler saat menjalankan ulang:
  ```bash
  npx expo start -c
  ```

---

## Konfigurasi Izin (`app.json`)

Aplikasi ini telah dikonfigurasi dengan plugin izin berikut di `app.json`:
- **Kamera** (`expo-camera`): izin mengakses kamera untuk mengambil foto.
- **Lokasi** (`expo-location`): izin lokasi saat aplikasi digunakan untuk menampilkan alamat dan data cuaca.
- **Galeri** (`expo-media-library`): izin menyimpan foto ke galeri perangkat (dengan `granularPermissions: ["photo"]`).

---

## Struktur Proyek

```text
CameraTimestampWeatherLocation/
├── assets/               # Ikon & splash screen aplikasi
├── App.tsx               # Kode utama aplikasi (kamera, lokasi, cuaca, preview, simpan)
├── app.json              # Konfigurasi Expo & izin native
├── eas.json              # Konfigurasi EAS Build (APK Android)
├── index.ts              # Entry point aplikasi
├── package.json          # Daftar dependensi dan script
├── tsconfig.json         # Konfigurasi TypeScript
└── README.md             # Dokumentasi proyek
```

---

## Catatan Tambahan

- **Expo Go vs Development Build**: Pada Expo Go Android terbaru, akses penuh media library dibatasi; aplikasi ini menggunakan *Scoped Storage* (`MediaLibrary.Asset.create`) untuk Android 11+ agar tetap dapat menyimpan foto langsung ke galeri. Untuk pengujian izin native secara penuh, buat *Development Build* dengan `npx expo run:android` atau `npx expo run:ios`.
- **Akurasi Lokasi**: Menggunakan `Location.Accuracy.Balanced` agar lebih cepat di dalam ruangan. Dapat diubah ke `Location.Accuracy.High` di `App.tsx` untuk presisi lebih tinggi di luar ruangan.
