# 📰 DailyBrief

Aplikasi berita harian berbasis **React Native** yang menampilkan berita terkini dari Indonesia, dilengkapi fitur autentikasi pengguna dan penyimpanan artikel favorit.

---

## ✨ Fitur Utama

- 🔐 **Autentikasi** — Login dan registrasi akun menggunakan Firebase Authentication
- 📰 **Berita Utama** — Menampilkan headline berita terbaru dari Indonesia via GNews API
- 🔍 **Pencarian Berita** — Cari artikel berdasarkan kata kunci
- ♾️ **Infinite Scroll** — Muat berita lebih banyak secara otomatis saat scroll ke bawah
- 🔖 **Simpan Artikel** — Bookmark artikel favorit yang tersimpan di Firestore
- 🗑️ **Hapus Bookmark** — Kelola daftar artikel tersimpan dengan mudah

---

---

## Nama Kelompok

1.    Muh. Rois Arrijal   : Frontend & Axios Specialist
2.    Jonathan Adi N.     : Backend, State & Firebase Specialist 

---

## 🗂️ Struktur Proyek

```
├── App.tsx                          # Entry point, mengelola sesi autentikasi
└── src/
    ├── config/
    │   └── firebaseConfig.ts        # Konfigurasi Firebase (Auth & Firestore)
    ├── api/
    │   └── newsApi.ts               # Integrasi GNews API
    └── components/
        ├── LoginScreen.tsx          # Halaman login & registrasi
        ├── Dashboard.tsx            # Halaman utama (berita + navigasi tab)
        └── SavedNews.tsx            # Halaman berita tersimpan
```

---

## 🛠️ Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| React Native | Framework aplikasi mobile |
| TypeScript | Static typing |
| Firebase Authentication | Manajemen akun pengguna |
| Firebase Firestore | Database berita tersimpan |
| GNews API | Sumber data berita |
| Axios | HTTP client untuk pemanggilan API |

---

## ⚙️ Instalasi & Menjalankan Proyek

### Prasyarat

- Node.js (v18 atau lebih baru)
- React Native CLI atau Expo CLI
- Akun [Firebase](https://firebase.google.com/)
- API Key [GNews](https://gnews.io/)

### Langkah Instalasi

1. **Clone repositori**
   ```bash
   git clone https://github.com/username/dailybrief.git
   cd dailybrief
   ```

2. **Install dependensi**
   ```bash
   npm install
   ```

3. **Konfigurasi Firebase**

   Buat project di [Firebase Console](https://console.firebase.google.com/), aktifkan **Authentication** (metode Email/Password) dan **Firestore Database**, lalu salin konfigurasi ke `src/config/firebaseConfig.ts`:
   ```ts
   const firebaseConfig = {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_AUTH_DOMAIN",
     projectId: "YOUR_PROJECT_ID",
     storageBucket: "YOUR_STORAGE_BUCKET",
     messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
     appId: "YOUR_APP_ID"
   };
   ```

4. **Konfigurasi GNews API**

   Daftar di [GNews.io](https://gnews.io/) untuk mendapatkan API key, lalu ganti nilai di `src/api/newsApi.ts`:
   ```ts
   const GNEWS_API_KEY = 'YOUR_GNEWS_API_KEY';
   ```

5. **Jalankan aplikasi**
   ```bash
   # Android
   npx react-native run-android

   # iOS
   npx react-native run-ios
   ```

---

## 🔒 Catatan Keamanan

> ⚠️ **Jangan menyimpan API key secara langsung di kode sumber.** Gunakan environment variable atau file `.env` yang sudah ditambahkan ke `.gitignore` untuk menjaga kerahasiaan kredensial sebelum mem-push ke repositori publik.

Contoh menggunakan `react-native-dotenv`:
```bash
npm install react-native-dotenv
```
```env
# .env
GNEWS_API_KEY=your_key_here
FIREBASE_API_KEY=your_key_here
```

---

## 📱 Alur Aplikasi

```
Buka App
   │
   ├── Belum login  →  LoginScreen  →  [Login / Daftar]
   │                                        │
   └── Sudah login  ←──────────────────────┘
            │
         Dashboard
            ├── Tab "Berita Utama"
            │       ├── Tampil headline (infinite scroll)
            │       ├── Cari berita berdasarkan keyword
            │       └── Simpan artikel ke favorit
            │
            └── Tab "Tersimpan"
                    ├── Tampil daftar artikel bookmarked
                    └── Hapus artikel dari favorit
```

---

## 🤝 Kontribusi

Pull request dan issue sangat disambut. Pastikan mengikuti konvensi kode yang sudah ada dan menguji perubahan sebelum mengajukan PR.

---

## 📄 Lisensi

Proyek ini menggunakan lisensi [MIT](LICENSE).
