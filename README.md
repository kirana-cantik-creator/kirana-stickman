# KIRANA STICKMAN
Created by KIRANA CANTIK.

## Cara main
Keyboard: A/D gerak, W lompat, S hindar, J pedang, K tendang, L skill, U ultimate.
Sentuh: joystick kiri + tombol kanan. Setiap karakter punya skill sendiri.

## Upload otomatis (paling mudah)
1. Di repo GitHub: Add file > Create new file, nama: `.github/workflows/unzip.yml`, isi dengan isi file `unzip.yml`, lalu Commit.
2. Upload `KIRANA-STICKMAN.zip` ke repo (Add file > Upload files).
3. Tunggu 1-2 menit (tab Actions): ZIP otomatis diekstrak ke root repo dan dihapus. Update berikutnya cukup upload ZIP baru.
4. Settings > Pages > Deploy from a branch > main > / (root).
Jika gagal: Settings > Actions > General > Workflow permissions > Read and write.

## Upload manual ke GitHub Pages
1. Buat repository baru, upload semua file (index.html, manifest.json, sw.js, folder assets/icons).
2. Settings > Pages > Deploy from a branch > main > / (root) > Save.
3. Buka https://USERNAME.github.io/NAMA-REPO/ lalu menu browser > "Tambahkan ke layar utama" untuk memasang sebagai aplikasi (bisa offline).

## Jadi APK dengan Capacitor
```
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/android
npx cap init KiranaStickman com.kirana.stickman --web-dir=www
mkdir www && cp -r index.html manifest.json sw.js assets www/
npx cap add android
npx cap sync
npx cap open android   # Build > Build APK di Android Studio
```
Kunci landscape: di android/app/src/main/AndroidManifest.xml tambahkan android:screenOrientation="sensorLandscape" pada <activity>.

## Kode cheat (Pengaturan)
170846 = +1.000.000 koin, 888888 = buka semua level.

## Build APK otomatis (GitHub Actions)
1. Buat file `.github/workflows/build-apk.yml` di repo (isi dari file `build-apk.yml`).
2. Tab Actions > "Build APK" > Run workflow. Tunggu sekitar 5-10 menit.
3. Unduh `KIRANA-STICKMAN.apk` dari halaman Releases (bisa langsung dari HP) lalu install.
APK ini versi debug (bisa diinstall langsung; untuk Play Store perlu APK bertanda tangan).

## Sinkron data ke GitHub
1. Buat repo PRIVATE khusus data, mis. `kirana-save`.
2. GitHub > Settings > Developer settings > Fine-grained tokens: akses hanya ke repo itu, izin Contents: Read and write.
3. Di game: Pengaturan > isi `user/kirana-save` dan token > Simpan. Tombol Kirim/Muat untuk sinkron; data juga otomatis terkirim setelah tiap pertarungan.
Token disimpan hanya di perangkat Anda. Fitur ini jalan di GitHub Pages dan APK (tidak di pratinjau Claude).
