# Paperka CMS App

Pembungkus aplikasi (Capacitor) untuk Pages CMS Paperka:
https://app.pagescms.org/github/dhiasryu/Paperka/main

Saat dibuka, aplikasi menampilkan layar pembuka singkat (logo, "Paperka CMS", dan tulisan *App made by @Ias_Ryu*), lalu masuk ke CMS. Isi layar pembuka ada di `www/index.html`.

## Build

Buka tab **Actions**, pilih workflow, lalu **Run workflow**:

| Workflow | Hasil | Perlu secrets? |
|---|---|---|
| **Build Android APK** | `app-debug.apk` (uji coba, tanda tangan debug) | Tidak |
| **Build Android Release (signed)** | `paperka-release.apk` (pasang langsung) dan `paperka-release.aab` (Google Play), keduanya bertanda tangan Paperka | Ya, 4 secret Android |
| **Build iOS (unsigned)** | IPA tanpa tanda tangan (untuk sideload AltStore/Sideloadly) | Tidak |
| **Build iOS (signed)** | IPA bertanda tangan Apple, bisa diunggah ke TestFlight | Ya, akun Apple Developer + 4 secret iOS |

Hasil build ada di bagian **Artifacts** pada halaman proses yang selesai.

## Tanda tangan Android

Keystore **tidak boleh** disimpan di repo ini (repo publik). Simpan di GitHub Secrets:

**Settings > Secrets and variables > Actions > New repository secret**

| Secret | Isi |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | seluruh isi `paperka-keystore-base64.txt` (satu baris) |
| `ANDROID_KEYSTORE_PASSWORD` | sandi keystore |
| `ANDROID_KEY_ALIAS` | `paperka` |
| `ANDROID_KEY_PASSWORD` | sandi kunci (sama dengan sandi keystore) |

Penting:
- **Cadangkan** `paperka-release.jks` dan sandinya di tempat aman. Jika hilang, APK baru tidak bisa menimpa aplikasi yang sudah terpasang (pengguna harus hapus lalu pasang ulang).
- Setiap build release menaikkan `versionCode` otomatis (nomor proses workflow), jadi APK baru bisa menimpa yang lama.
- Untuk Google Play, aktifkan **Play App Signing** saat mengunggah AAB pertama. Kunci ini lalu berperan sebagai *upload key* yang bisa diganti bila bocor.

Membuat keystore sendiri (alternatif, di komputer Anda):

```bash
keytool -genkeypair -v -storetype PKCS12 -keystore paperka-release.jks \
  -alias paperka -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 paperka-release.jks > paperka-keystore-base64.txt   # macOS: base64 -i paperka-release.jks
```

## Tanda tangan iOS

iOS **mewajibkan akun Apple Developer Program** (berbayar, sekitar US$99 per tahun) untuk aplikasi yang bisa dipasang di iPhone biasa atau diunggah ke TestFlight/App Store. Tanpa akun itu, gunakan workflow **unsigned** dan pasang lewat AltStore atau Sideloadly dengan Apple ID gratis (tanda tangan berlaku 7 hari).

Setelah punya akun, buat API key di **App Store Connect > Users and Access > Integrations > App Store Connect API** (peran *App Manager* atau *Admin*), lalu isi secrets:

| Secret | Isi |
|---|---|
| `APPLE_TEAM_ID` | Team ID (developer.apple.com > Membership details) |
| `ASC_KEY_ID` | Key ID dari API key |
| `ASC_ISSUER_ID` | Issuer ID (di halaman yang sama) |
| `ASC_KEY_P8_BASE64` | `base64 -i AuthKey_XXXX.p8` (isi berkas .p8 yang diunduh, dalam base64) |

Workflow **Build iOS (signed)** memakai signing otomatis: Xcode membuat sertifikat dan provisioning profile lewat API key tersebut. Bundle ID `com.paperka.cms` (dari `capacitor.config.json`) akan didaftarkan otomatis jika belum ada. Pilih metode ekspor `app-store-connect` untuk TestFlight (centang "Unggah ke TestFlight" agar langsung terkirim). Metode `ad-hoc` dan `development` hanya berlaku untuk perangkat yang sudah didaftarkan di akun Apple Anda.

> Catatan: workflow iOS signed belum pernah dijalankan karena memerlukan akun Apple Developer. Jika ada galat saat pertama kali dicoba, kirimkan log-nya agar bisa diperbaiki.

Perhatikan juga bahwa App Store meninjau aplikasi yang hanya membungkus situs web dengan ketat (Guideline 4.2). Untuk penggunaan internal pengurus, TestFlight biasanya cukup.

## Berkas rahasia

`.gitignore` sudah memblokir `*.jks`, `*.keystore`, `*.p12`, `*.p8`, `*.mobileprovision`, dan `*-base64.txt`. Jangan pernah menaruh berkas semacam itu di repo.
