# Dzamaraz Barbershop — Android APK

Aplikasi pembukuan offline berbasis HTML yang dibungkus menjadi aplikasi Android menggunakan Capacitor. Data dicatat di penyimpanan lokal aplikasi pada perangkat.

## Cara membuat APK hanya dengan HP Android

1. Ekstrak ZIP ini di HP.
2. Buka GitHub melalui browser dan buat repository baru bernama `dzamaraz-barbershop`.
3. Pilih **Add file → Upload files**.
4. Unggah seluruh ISI folder proyek ini, termasuk folder tersembunyi `.github` dan file `capacitor.config.json`, `package.json`, serta folder `www`.
5. Tekan **Commit changes**.
6. Buka tab **Actions** pada repository. Workflow **Build APK Dzamaraz Barbershop** akan berjalan otomatis.
7. Tunggu sampai status workflow hijau. Buka hasil run, gulir ke **Artifacts**, lalu unduh `Dzamaraz-Barbershop-APK`.
8. Ekstrak ZIP artifact, lalu buka `app-debug.apk` dan izinkan instalasi dari sumber tersebut jika Android memintanya.

Jika Actions belum berjalan otomatis: buka tab **Actions**, pilih workflow tersebut, tekan **Run workflow**.

## Fitur

- Modal awal usaha dan perhitungan sisa pengembalian modal.
- Maksimal 25 catatan pemasukan pelanggan per hari.
- Pengeluaran lain-lain dan operasional opsional; kosong berarti Rp0.
- Rekap pemasukan, pengeluaran, dan hasil bersih.
- Periode pencatatan 30 November 2026 sampai 30 November 2041.
- Backup JSON, restore, dan ekspor CSV.
- Tema hitam marmer dengan aksen emas.

## Catatan penting

APK ini adalah build debug untuk instalasi pribadi, bukan rilis Play Store. Data tersimpan lokal di perangkat; lakukan backup JSON secara berkala. Menghapus data aplikasi dapat menghapus catatan yang belum dicadangkan.
