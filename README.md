# Aedbot APK

APK Android untuk [aedbot.pages.dev](https://aedbot.pages.dev) — dibangun otomatis lewat GitHub Actions, cukup dari HP.

Repo ini **hanya berisi satu file**: `.github/workflows/build-apk.yml`. Seluruh project Android
(Kotlin, layout, ikon, Gradle) di-generate oleh workflow itu setiap kali build.

## Fitur APK

- WebView full-screen ke `https://aedbot.pages.dev`
- Splash screen dengan logo dari situs
- Pull-to-refresh
- Tombol back kembali ke halaman sebelumnya
- Halaman error + tombol "Coba lagi" saat koneksi gagal
- Link ke host lain dibuka di browser
- **Auto-update** — cek GitHub Releases saat app dibuka, tampilkan dialog update, unduh & install APK baru
- **Tanda tangan permanen** — keystore dibuat sekali, build berikutnya memakai kunci yang sama
- Ikon adaptif + monochrome (themed icons Android 13+)

## Cara build

1. Push ke branch `main` (atau jalankan manual: tab **Actions** → **Build APK** → **Run workflow**)
2. Tunggu ±3–5 menit
3. Buka tab **Releases** → unduh `app-release.apk`
4. Install di HP (aktifkan "Install unknown apps")

Setiap build otomatis membuat release baru dengan tag `build-<nomor>`.

## Cara update

- Buka app → kalau ada versi lebih baru, muncul dialog **"Versi baru tersedia"**
- Tap **Update** → APK diunduh → installer terbuka → install
- Karena semua build ditandatangani dengan keystore yang sama, update menimpa versi lama tanpa uninstall

Saat pertama kali update, Android akan minta izin **"Install unknown apps"** untuk aplikasi Aedbot —
izinkan sekali, setelah itu update berikutnya lancar.

## Tanda tangan (signing)

- Run pertama membuat keystore baru (`signing/release.jks`) lalu menyimpannya ke repo sebagai
  `signing/release.jks.b64` (teks base64)
- Build berikutnya membaca file itu → tanda tangan tetap sama
- Kalau keystore hilang/rusak, workflow otomatis membuat ulang dan meng-commit-nya lagi

Password keystore: `aedbot-keystore-2026`, alias: `aedbot`.

> **Penting:** keystore dan password-nya ada di repo. Pastikan repo ini **private**.
> Kalau mau pakai keystore sendiri, tambahkan secret `KEYSTORE_BASE64` (dan `KEYSTORE_PASSWORD`,
> `KEY_ALIAS`, `KEY_PASSWORD`) di **Settings → Secrets and variables → Actions** — secret akan
> dipakai menggantikan keystore di repo.

## Kustomisasi

Semua ada di `.github/workflows/build-apk.yml`:

| Yang diubah | Cari di workflow |
|---|---|
| Nama app | `<string name="app_name">Aedbot</string>` |
| Package ID | `namespace = "dev.aedbot.app"` dan `applicationId = "dev.aedbot.app"` |
| URL target | `APP_HOST = "aedbot.pages.dev"` dan `START_URL = "https://aedbot.pages.dev/"` |
| Warna | blok `colors.xml` (`background`, `accent`, dll.) |
| Logo | otomatis diambil dari `https://aedbot.pages.dev/favicon.svg` |
| Versi Android | `minSdk = 26`, `targetSdk = 35`, `compileSdk = 35` |

Versi app (`versionCode` / `versionName`) mengikuti nomor build Actions secara otomatis.

## Struktur repo

