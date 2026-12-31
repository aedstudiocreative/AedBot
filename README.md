# Aedbot APK

APK Android untuk [aedbot.pages.dev](https://aedbot.pages.dev) — dibangun otomatis lewat GitHub Actions, cukup dari HP.

Repo ini **hanya berisi satu file**: `.github/workflows/build-apk.yml`. Seluruh project Android
(Kotlin, layout, ikon, Gradle) di-generate oleh workflow itu setiap kali build.

## Fitur APK

- WebView full-screen ke `https://aedbot.pages.dev`
- Splash screen dengan logo dari situs
- Tombol back: kembali ke halaman sebelumnya; di halaman awal muncul dialog **"Keluar aplikasi"**
- Halaman error + tombol "Coba lagi" saat koneksi gagal
- Link ke host lain dibuka di browser
- **Menu ⋮** di pojok kanan atas → Cek update · Muat ulang · Keluar
- **Auto-update** — cek `version.json` di GitHub Pages saat app dibuka, tampilkan dialog update, unduh & install APK baru
- **Tanda tangan permanen** — keystore di GitHub Secrets, semua build memakai kunci yang sama
- Ikon adaptif + monochrome (themed icons Android 13+)

Pull-to-refresh sengaja **tidak dipakai** — refresh cukup lewat menu **⋮ → Muat ulang**.

## Cara build

1. Push ke branch `main` (atau jalankan manual: tab **Actions** → **Build APK** → **Run workflow**)
2. Tunggu ±3–5 menit
3. Unduh APK dari salah satu:
   - **GitHub Pages**: `https://<user>.github.io/<repo>/app-release.apk`
   - tab **Releases** → `app-release.apk`
4. Install di HP (aktifkan "Install unknown apps")

Setiap build otomatis:
- menulis `app-release.apk`, `version.json`, `index.html` ke branch `gh-pages`
- membuat release dengan tag `build-<nomor>`

## Cara update

- **Otomatis**: buka app → kalau ada versi lebih baru, muncul dialog **"Versi baru tersedia"**
- **Manual**: tap tombol **⋮** di kanan atas → **Cek update**
- Tap **Update** → APK diunduh → installer terbuka → install

Karena semua build ditandatangani dengan keystore yang sama, update menimpa versi lama tanpa uninstall.
Saat pertama kali update, Android akan minta izin **"Install unknown apps"** untuk Aedbot — izinkan sekali.

## Tanda tangan (signing)

Keystore **hanya** disimpan di GitHub Secrets:

| Secret | Isi |
|---|---|
| `KEYSTORE_BASE64` | isi file `.jks` yang di-base64 (`base64 -w0 release.jks`) |
| `KEYSTORE_PASSWORD` | password keystore |
| `KEY_ALIAS` | alias key |
| `KEY_PASSWORD` | password key |

> **Penting:** jangan pernah commit keystore atau password-nya ke repo. Kalau secret
> `KEYSTORE_BASE64` belum diisi, workflow akan membuat keystore baru otomatis dan menyimpannya
> sebagai `signing/release.jks.b64` di repo — hapus file itu dan pindahkan ke Secrets supaya
> tanda tangan tetap permanen dan tidak bocor.

## GitHub Pages

- **Settings → Pages → Source: Deploy from a branch → branch `gh-pages` → `/ (root)` → Save**
- Halaman download: `https://<user>.github.io/<repo>/`
- File `version.json` dipakai app untuk cek update:

```json
{
  "versionCode": 12,
  "versionName": "1.0.12",
  "apkUrl": "https://<user>.github.io/<repo>/app-release.apk",
  "builtAt": "2026-12-31T12:00:00Z"
}

