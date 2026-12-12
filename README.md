# Aguz Celluler — Android Studio Project

Aplikasi pembukuan konter pulsa berbasis Android (Kotlin + WebView lokal).

## Login awal
- Kata sandi awal: `123456`
- Setelah berhasil masuk, buka **Pengaturan** lalu ganti kata sandi.
- Kata sandi disimpan sebagai hash SHA-256 di SharedPreferences Android, bukan sebagai teks biasa.

## Fitur
- Dashboard ringkasan omzet, laba, kas, dan transaksi.
- Transaksi pulsa, paket data, token listrik, aksesoris, dan lainnya.
- Catatan kas masuk/keluar.
- Hitung laba berdasarkan harga modal dan harga jual.
- Stok produk sederhana.
- Data pelanggan, piutang, pembayaran, dan hapus pelanggan.
- Laporan harian/bulanan.
- Ekspor dan impor backup JSON.

## Membuat APK di Windows 10
1. Ekstrak ZIP ini.
2. Buka Android Studio → **Open** → pilih folder `AguzCellulerAndroid`.
3. Tunggu Gradle Sync selesai. Jika diminta, pasang Android SDK Platform 35.
4. Pilih **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. APK biasanya berada di `app/build/outputs/apk/debug/app-debug.apk`.
6. Pindahkan APK ke HP Android dan instal. Izinkan instalasi dari sumber yang Anda percaya jika diminta.

Aplikasi menyimpan catatan di perangkat. Gunakan menu **Backup** secara berkala agar data aman.
