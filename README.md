# ISLAND PURSUIT: POLICE CHASE

Game balap & kejar-kejaran polisi open-world untuk **Android** (arm64-v8a), dibuat dengan Godot 4.3.

## ⬇️ Download APK (versi terbaru: v1.4.0)

➡️ **[Unduh ISLAND_PURSUIT_POLICE_CHASE.apk (29,0 MB / ±27,7 MiB)](https://github.com/sabrilhairil99-coder/island-pursuit/releases/download/v1.4.0/ISLAND_PURSUIT_POLICE_CHASE.apk)**

Atau buka halaman rilisnya: [Releases » v1.4.0](https://github.com/sabrilhairil99-coder/island-pursuit/releases/tag/v1.4.0) (ada juga file zip source/project di bagian *Assets*).

| | |
|---|---|
| Versi | 1.4.0 (versionCode 6), export debug |
| Ukuran APK | 29.021.518 byte (27,7 MiB) |
| Android minimal | 5.0 (API 21), target API 34 |
| Prosesor | 64-bit `arm64-v8a` (Xiaomi M2101K6G: cocok) |
| Layar | Landscape otomatis |
| SHA-256 APK | `8d0f227e443b4cfa2acb77aad9dc98286fa6de2b2360094a8a74eba5da39ac15` |
| ZIP source | 2.691.653 byte, SHA-256 `ad7224c901a323244d0e9623831426335525cd3fba241439cb6225e2a94603f9` |

### Yang baru di v1.4.0
- **Lobby jadi panggung 3D hidup**: hutan (58 pohon, 38 semak, cahaya + bayangan) dengan supercar berputar pelan di atas panggung dan kamera bergoyang halus; panel menu semi-transparan gelap di atasnya; kredit kecil **"by Sabril"** di footer lobby.
- **Transisi halus**: menu lobby meluncur masuk, SETTINGS / GARAGE meluncur dari kanan sambil menu lobby memudar, mulai main pakai fade lembut dari gelap.
- **Mobil baru**: hatchback, van, muscle car (otomatis dapat di save lama); warna mobil lalu lintas acak.
- **Rampok toko (RPG)**: 5 toko dengan penjaga; tahan **E / USE** di lingkaran depan toko yang buka → Rp 650–1.400, toko tutup ±45 detik, alarm bunyi, polisi dapat laporan (heat +26 → kejaran mulai di heat 12+).
- **Pejalan kaki + suara**: sampai 12 NPC di trotoar, ngobrol, lari dari mobil ngebut, bereaksi saat klakson — 20 klip suara Indonesia hasil sintesis khusus (bukan rekaman orang).
- **Efek tabrakan**: serpihan + asap, suara hancur berlapis, kamera goyang, kilatan merah-oranye di tepi layar, angka kerusakan melayang di HUD.
- Kredit **"by Sabril"** juga muncul di intro BRX.

### Belum ada / catatan jujur
- Mode jalan kaki (on-foot) ada kodenya di project tapi **belum disambungkan ke kontrol in-game** di build ini.
- APK sudah diverifikasi sebagai artefak (tanda tangan v1+v2+v3, zipalign, lib arm64, 20 klip suara masuk, 75/75 tes headless lulus) tapi **belum diuji instal / main di HP fisik**.

## 📲 Cara install di HP Xiaomi (MIUI / HyperOS)

1. Buka link download di atas pakai browser HP (Chrome / browser bawaan). Jangan lewat aplikasi chat kalau di sana tombolnya cuma panah "buka" (↗).
2. Pilih **Download** / **Unduh**. Jika browser memberi peringatan "file berbahaya", pilih **Download anyway / Tetap unduh**. Ini normal untuk APK di luar Play Store.
3. Buka **File Manager → Download**, lalu ketuk `ISLAND_PURSUIT_POLICE_CHASE.apk` → **Install / Pasang**.
4. Kalau muncul **"Install unknown apps" / "Instal aplikasi tak dikenal"**, aktifkan izinnya untuk browser atau File Manager yang kamu pakai, lalu kembali dan pasang lagi.
5. Kalau MIUI menolak dengan **"Blocked by policy" / aplikasi berbahaya**: sementara matikan **Scan device for security threats** di Security → Settings, atau aktifkan **Airplane mode** saat memasang, lalu coba lagi.
6. Kalau sebelumnya terpasang versi lama dan muncul pesan bentrok tanda tangan, **uninstall dulu** yang lama lalu pasang yang baru.

Cara bedain file baru dengan yang lama:
- Yang **baru (v1.4.0)**: ±27,7 MiB di File Manager, lobby-nya hutan 3D dengan supercar muter.
- Yang **lama**: v1.2.0 ±25,8 MiB, v1.3.0 ±25,9 MiB.

Install lewat komputer (opsional, mode debug USB aktif):

```bash
adb install -r ISLAND_PURSUIT_POLICE_CHASE.apk
```

## Catatan
- APK ditandatangani dengan **debug key standar** (bukan kunci rilis / Play Store), hanya untuk dipasang manual di HP sendiri.
- Sumber project Godot 4.3 ada di file zip pada halaman rilis.

## Kontrol singkat
- Sentuh: tombol gas/rem di kanan, setir di kiri (bisa dibalik di Settings), tombol pause (II) di pojok, tombol USE untuk mulai misi / buka garasi / tahan merampok toko.
- Pause → **Settings**, **Main Menu (Lobby)**, Resume, Garage, Map, Save, Load, Quit.
- Detail lengkap ada di `GAMEPLAY_CONTROLS.md` di dalam zip project.
