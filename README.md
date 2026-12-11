# MyDoctor

Aplikasi mobile konsultasi dokter berbasis **React Native** yang terintegrasi dengan **Firebase** (Authentication & Realtime Database) untuk autentikasi pengguna, daftar dokter berdasarkan kategori dan rating, daftar rumah sakit, berita kesehatan, serta fitur chat konsultasi secara real-time.

---

## Fitur Utama

- **Onboarding & Autentikasi**: Halaman `Splash`, `GetStarted`, `Register`, `Login`, dan `UploadPhoto` (menggunakan `react-native-image-picker`).
- **Beranda Dokter (`Doctor`)**: Menampilkan profil pengguna, kategori dokter, daftar dokter dengan rating tertinggi (*top-rated doctors*), dan berita kesehatan (*good news*).
- **Pilih & Profil Dokter (`ChooseDoctor`, `DoctorProfile`)**: Melihat daftar dokter berdasarkan kategori serta detail profil dokter.
- **Konsultasi Real-Time (`Chatting`, `Messages`)**: Fitur percakapan langsung dengan dokter yang tersimpan di Firebase Realtime Database beserta daftar riwayat pesan.
- **Daftar Rumah Sakit (`Hospitals`)**: Menampilkan informasi rumah sakit yang tersedia dari Firebase Realtime Database.
- **Profil Pengguna (`UserProfile`, `UpdateProfile`)**: Melihat dan memperbarui data profil pengguna.
- **Notifikasi & Feedback UI**: Dukungan notifikasi lokal (`react-native-push-notification`), pesan flash (`react-native-flash-message`), dan loading state global menggunakan Redux.

---

## Teknologi yang Digunakan

| Kategori | Pustaka / Tools |
| :--- | :--- |
| **Framework** | React Native `0.68.2`, React `17.0.2` |
| **Navigasi** | `@react-navigation/native`, `@react-navigation/native-stack`, `@react-navigation/bottom-tabs` |
| **State Management** | `redux`, `react-redux` |
| **Backend & Database** | `firebase` (`9.6.11` — Auth & Realtime Database) |
| **Penyimpanan Lokal** | `@react-native-async-storage/async-storage` |
| **Media & Ikon** | `react-native-image-picker`, `react-native-svg`, `react-native-svg-transformer` |
| **Notifikasi & Pesan** | `react-native-push-notification`, `react-native-flash-message` |

---

## Struktur Proyek

```text
ReactNative-MyDoctor/
├── android/                  # Konfigurasi native Android
├── ios/                      # Konfigurasi native iOS
├── firebase/                 # Referensi data & konfigurasi Firebase (realtime_database, storage)
├── Firebase Chat Schema      # Dokumentasi struktur node chat & messages di Realtime Database
├── src/
│   ├── assets/               # Aset gambar dummy, ikon SVG, ilustrasi, dan JSON lokal
│   ├── components/           # Komponen UI reusable (atoms & molecules)
│   ├── config/               # Konfigurasi Firebase (Fire) dan mapping error (FireError)
│   ├── pages/                # Halaman aplikasi (Splash, Login, Register, Doctor, Chatting, dll.)
│   ├── redux/                # Global state store (store.js)
│   ├── router/               # Konfigurasi Stack & Bottom Tab Navigator
│   ├── utils/                # Helper (colors, fonts, date, localstorage, notification, showMessage, useForm)
│   └── App.js                # Entry point aplikasi dengan Redux Provider & NavigationContainer
├── app.json
├── package.json
└── index.js
```

---

## Prasyarat

Pastikan lingkungan pengembangan React Native sudah terpasang:

- **Node.js** (disarankan versi yang kompatibel dengan React Native 0.68)
- **Yarn** atau **npm**
- **Android Studio** & **Android SDK** (untuk menjalankan di Android)
- **Xcode** & **CocoaPods** (khusus macOS, untuk menjalankan di iOS)

---

## Instalasi & Menjalankan Aplikasi

1. **Clone repositori**

   ```bash
   git clone <url-repositori-anda>
   cd ReactNative-MyDoctor
   ```

2. **Install dependensi**

   ```bash
   yarn install
   # atau
   npm install
   ```

3. **Konfigurasi Firebase**

   Sesuaikan kredensial proyek Firebase Anda pada file `src/config/Fire/index.js`. Referensi struktur database dan storage tersedia di folder `firebase/` serta file `Firebase Chat Schema`.

4. **Install CocoaPods (khusus iOS)**

   ```bash
   cd ios && pod install && cd ..
   ```

5. **Jalankan Metro Bundler**

   ```bash
   yarn start
   # atau
   npm start
   ```

6. **Jalankan Aplikasi**

   - **Android**:
     ```bash
     yarn android
     # atau
     npm run android
     ```
   - **iOS**:
     ```bash
     yarn ios
     # atau
     npm run ios
     ```

---

## Skrip Tersedia

| Perintah | Deskripsi |
| :--- | :--- |
| `yarn start` / `npm start` | Menjalankan Metro Bundler (`react-native start`) |
| `yarn android` / `npm run android` | Build dan jalankan aplikasi di emulator/perangkat Android |
| `yarn ios` / `npm run ios` | Build dan jalankan aplikasi di simulator/perangkat iOS |
| `yarn test` / `npm test` | Menjalankan unit test dengan Jest |
| `yarn lint` / `npm run lint` | Memeriksa gaya kode dengan ESLint |
