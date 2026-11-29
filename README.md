# Nusa Wallet (Android)

Aplikasi Android untuk ekosistem **Nusacoin (NUX) / Nusachain**. Aplikasi ini berupa *shell* WebView berbasis Kotlin yang memuat halaman HTML dari folder `assets`, sehingga tampilan dan fitur dapat diubah cukup dengan mengedit file HTML.

- Package: `org.nusacoin.nusawallet`
- Min SDK 28 (Android 9), target/compile SDK 34
- Build: Gradle (Kotlin DSL), JDK 17

## Fitur Utama

| Menu | Keterangan |
|------|------------|
| **Dompet** | Membuka `features/Nusa-Card.html` (Nusa Card Wallet: paper wallet, dekripsi private key, live wallet). |
| **DApps** | Direktori ekosistem (Tools, Explorer, Pool, Sumber Daya, Pengantar) + bagian **Fitur Aplikasi**. |
| **Toko** | Membuka `features/shop.html`; portal Seller/Admin lewat `features/login.html`. |
| **Pembaruan** | Cek rilis terbaru di GitHub dan unduh/instal APK dari dalam aplikasi. |

Aplikasi membutuhkan koneksi internet (font, ikon, dan layanan Nusachain dimuat dari web).

## Izin Aplikasi

| Izin | Kegunaan |
|------|----------|
| `INTERNET`, `ACCESS_NETWORK_STATE` | Memuat layanan Nusachain dan cek koneksi |
| `CAMERA` | Scan QR |
| `WRITE_EXTERNAL_STORAGE` | Menyimpan file ke Download (perangkat lama) |
| `REQUEST_INSTALL_PACKAGES` | Memasang pembaruan APK |

## Keamanan

- Halaman lokal disajikan lewat `WebViewAssetLoader` (`https://appassets.androidplatform.net/`), tanpa JavaScript bridge pada daftar fitur.
- Link web biasa dibuka di browser dalam aplikasi; file unduhan (`.apk`, `.zip`, `.pdf`, dll.) dan skema lain diserahkan ke aplikasi/browser HP.
- **Private key tidak pernah boleh dibagikan.** Simpan cadangan paper wallet di tempat aman dan offline.
