# FatiCode
Professional Android Development Studio

Turunan Android Code Studio (https://github.com/AndroidCSOfficial/android-code-studio), lisensi GPL-3.0.
Jika APK dibagikan, source code wajib ikut tersedia dengan lisensi yang sama.

## Build lewat GitHub Actions
1. Buat repository baru, unggah seluruh isi folder ini (termasuk folder .github), branch `main`.
2. Tab Actions > Build FatiCode > Run workflow > pilih Debug atau Release.
3. Unduh APK dari bagian Artifacts. Pilih arm64-v8a untuk kebanyakan HP.

## Signing Release
Tambahkan di Settings > Secrets and variables > Actions:
KEYSTORE_BASE64 (`base64 -w0 key.jks`), KEYSTORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD.
Tanpa secrets, hanya Debug yang bisa dibuild; kunci debug berbeda tiap run, jadi uninstall dulu sebelum memasang versi baru.

## Application ID
Masih `com.tom.rv2ide`. Bootstrap terminal dan paket (JDK dll.) dikompilasi untuk path
/data/data/com.tom.rv2ide. Mengganti ke com.fatix.faticode memerlukan build ulang bootstrap dan
repository paket dengan termux-packages. Akibatnya FatiCode tidak bisa terpasang bersamaan dengan Android Code Studio.

## Penggunaan dan SDK
Saat pertama dibuka, ikuti onboarding untuk memasang JDK dan Android SDK (perlu internet dan beberapa GB ruang).
Lalu buat atau buka proyek, edit, dan jalankan build. Login GitHub untuk push diatur lewat terminal (git).

## Belum dikerjakan
Liquid Glass, dashboard baru, GitHub Cloud Build di dalam aplikasi, template tambahan, filter log, updater sendiri.

## Cara mengunggah
Jangan pakai upload lewat web GitHub: ada file di atas 25 MB. Gunakan git (PC atau Termux):

    git init -b main
    git add -f .
    git commit -m "FatiCode"
    git remote add origin https://github.com/USERNAME/faticode.git
    git push -u origin main

Saat diminta password, pakai Personal Access Token dengan izin repo dan workflow.
