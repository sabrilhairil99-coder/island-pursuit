# ISLAND PURSUIT: POLICE CHASE

Game balap & kejar-kejaran polisi open-world untuk **Android** (arm64-v8a), dibuat dengan Godot 4.3.

## ⬇️ Download APK (versi terbaru: v1.2.0)

➡️ **[Unduh ISLAND_PURSUIT_POLICE_CHASE.apk (27,1 MB)](https://github.com/sabrilhairil99-coder/island-pursuit/releases/download/v1.2.0/ISLAND_PURSUIT_POLICE_CHASE.apk)**

Atau buka halaman rilisnya: [Releases » v1.2.0](https://github.com/sabrilhairil99-coder/island-pursuit/releases/tag/v1.2.0) (ada juga file zip source/project di bagian *Assets*).

| | |
|---|---|
| Versi | 1.2.0 (versionCode 3) |
| Ukuran | 27.103.480 byte (27,1 MB / ±25,8 MiB) |
| Android minimal | 5.0 (API 21), target API 34 |
| Prosesor | 64-bit `arm64-v8a` (Xiaomi M2101K6G: cocok) |
| Layar | Landscape otomatis |
| SHA-256 APK | `89ec322500fba6edca9c34c4b4adececec511fd6c5bf46fe0a2945d6577c5fa3` |

### Yang baru di v1.2.0
- **Intro animasi BRX merah-putih** (±4,5 detik) sebelum masuk lobby: latar merah menyala ke putih, garis kecepatan, huruf **BRX** putih berbingkai merah yang mengunci dengan kilatan, plus efek suara whoosh + dentum. Ketuk layar (atau tombol Back) untuk melewati. Hanya muncul sekali tiap game dibuka.
- Lobby dengan tombol **PLAY / GARAGE / EVENTS / MAP / SETTINGS / QUIT**.
- Ikon peluncur & splash screen supercar oranye hasil kejaran polisi.
- Semua pengaturan (grafik, suara, kontrol sentuh, dll.) langsung berlaku dan tersimpan.

## 📲 Cara install di HP Xiaomi (MIUI / HyperOS)

1. Buka link download di atas pakai browser HP (Chrome / browser bawaan). Jangan lewat aplikasi chat kalau di sana tombolnya cuma panah "buka" (↗).
2. Pilih **Download** / **Unduh**. Jika browser memberi peringatan "file berbahaya", pilih **Download anyway / Tetap unduh**. Ini normal untuk APK di luar Play Store.
3. Buka **File Manager → Download**, lalu ketuk `ISLAND_PURSUIT_POLICE_CHASE.apk` → **Install / Pasang**.
4. Kalau muncul **"Install unknown apps" / "Instal aplikasi tak dikenal"**, aktifkan izinnya untuk browser atau File Manager yang kamu pakai, lalu kembali dan pasang lagi.
5. Kalau MIUI menolak dengan **"Blocked by policy" / aplikasi berbahaya**: sementara matikan **Scan device for security threats** di Security → Settings, atau aktifkan **Airplane mode** saat memasang, lalu coba lagi.
6. Kalau sebelumnya sudah terpasang versi lama (v1.1.0) dan muncul pesan bentrok tanda tangan, **uninstall dulu** yang lama lalu pasang yang baru.

Cara bedain file baru dengan yang lama:
- Yang **baru**: ukuran ±27,1 MB di browser / ±25,8 MiB di File Manager, ikon **supercar oranye**, ada intro **BRX merah-putih** saat dibuka.
- Yang **lama**: ±24,37 MB.

Install lewat komputer (opsional, mode debug USB aktif):

```bash
adb install -r ISLAND_PURSUIT_POLICE_CHASE.apk
```

## Catatan
- APK ditandatangani dengan **debug key standar** (bukan kunci rilis / Play Store), hanya untuk dipasang manual di HP sendiri.
- Masih dalam tahap uji: belum diuji di HP fisik dalam proses build, hanya diverifikasi sebagai artefak (paket, tanda tangan, struktur, boot headless, 58/58 tes otomatis).
- Sumber project Godot 4.3 ada di file zip pada halaman rilis.

## Kontrol singkat
- Sentuh: tombol gas/rem di kanan, setir di kiri (bisa dibalik di Settings), tombol pause (II) di pojok.
- Pause → **Settings**, **Main Menu (Lobby)**, Resume, Garage, Map, Save, Load, Quit.
- Detail lengkap ada di `GAMEPLAY_CONTROLS.md` di dalam zip project.
