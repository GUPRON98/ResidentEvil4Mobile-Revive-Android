# Resident Evil 4 Mobile — Revive Edition (ARM64 Android)

Port/revival **Resident Evil 4 Mobile Edition** untuk perangkat **Android modern 64-bit (`arm64-v8a`)** — kini berjalan mulus di **Android 8.0 hingga Android 16** (termasuk HP 64-bit-only, sudah diuji di Android 16!) berkat runtime **ARM64 + Dynarmic A32**, lengkap dengan **Mode 60 FPS**, **Resolusi Native Layar Penuh**, **Grafis HD (Anti-Aliasing & Tekstur Anisotropic)**, serta **Menu Overlay `★ CHEAT RE4`** langsung di dalam game!

![Resident Evil 4 Mobile Revive - Title Screen](screenshots/title-screen.jpg)

## Screenshot

| | |
| --- | --- |
| ![Gameplay 1](screenshots/gameplay-1.jpg) | ![Gameplay 2](screenshots/gameplay-2.jpg) |
| ![Gameplay 3](screenshots/gameplay-3.jpg) | ![Title Screen](screenshots/title-screen.jpg) |

*Diambil langsung di HP Android (landscape) dengan overlay `★` dan FPS counter aktif.*

---

## Kredit & Apresiasi

- **Capcom** — Pengembang asli *Resident Evil 4 Mobile Edition*.
- **Dynarmic Contributors** — Atas engine JIT ARM32-ke-ARM64 (`Dynarmic A32`) yang memungkinkan game klasik 32-bit hidup kembali di perangkat Android 64-bit modern.

---

## Showcase Fitur Utama

- **Kompatibel Penuh Android 64-bit (`arm64-v8a`)**: Dilengkapi library native `libre4arm64.so` berbasis **Dynarmic A32**, sehingga bisa diinstal & dimainkan di HP Android modern yang sudah tidak mendukung aplikasi 32-bit.
- **All-in-One APK (Tanpa OBB Terpisah)**: Seluruh aset game (`resource00.pak` & `Acv_Sound.bin.png`) sudah terpaket rapi di dalam satu APK (~85 MB) — cukup instal lalu langsung main!
- **Resolusi Native Layar Penuh & Pemetaan Sentuh Akurat**: Otomatis menyesuaikan resolusi asli layar perangkat agar gambar lebih tajam dan respons sentuh tetap presisi.
- **Overlay In-Game `★ CHEAT RE4` (Geser `↕` & Simpan Otomatis)**:
  - **Counter FPS Real-Time**: Pantau performa FPS langsung di layar.
  - **Preset Kualitas Grafis** *(resolusi tetap native layar)*:
    - **Ringan**: Anti-Aliasing mati, tekstur halus, kabut mati, 60 FPS.
    - **Sedang**: Tekstur tajam Anisotropic 4x, 60 FPS.
    - **Tinggi**: Anti-Aliasing + tekstur tajam Anisotropic 8x, 60 FPS.
    - **Kualitas Otomatis (Ikut FPS)**: Menyesuaikan preset grafis secara dinamis mengikuti FPS real-time.
  - **Toggle Grafis HD Individual**: `Anti-Aliasing`, `Tekstur HD`, dan `Mode 60 FPS` (ON/OFF instan).
  - **8 Cheat Lengkap + Master Toggle (`SEMUA Cheat ON/OFF`)**:
    - `Darah Penuh`
    - `Darah Ashley Penuh`
    - `Ashley Kuat`
    - `Ammo Tak Habis`
    - `Senjata Kuat`
    - `Laser Stun`
    - `PTAS Maks`
    - `PTAS Naik Cepat`

## Info Build Terbaru

| Detail | Nilai |
| --- | --- |
| **Nama Aplikasi** | Resident Evil 4 (Revive Edition) |
| **Package ID** | `jjp.co.capcom.android.googleplay.Evil4` |
| **Versi** | `1.3.1` (`versionCode 10024`) |
| **Ukuran APK** | ~85 MB *(All-in-One, sudah termasuk data game)* |
| **Kompatibilitas Android** | Android 8.0 (API 26) – **Android 16** *(tested on Android 16)* |
| **Arsitektur** | `arm64-v8a` |

## Cara Menggunakan

1. Unduh **`ResidentEvil4Mobile-v1.3.1.apk`** dari halaman **Releases**.
2. Instal APK di perangkat Android Anda (aktifkan izin instalasi dari sumber tidak dikenal jika diminta).
3. Buka **Resident Evil 4** dan langsung main — tidak perlu ekstrak OBB/data tambahan.
4. Ketuk tombol overlay **`★ CHEAT RE4`** (bisa digeser ke atas/bawah `↕`) kapan saja untuk mengatur kualitas grafis, mode 60 FPS, atau menyalakan cheat.

---

## English Version

**Resident Evil 4 Mobile — Revive Edition** brings the classic *Resident Evil 4 Mobile Edition* back to life on **modern 64-bit Android (`arm64-v8a`)** devices (**Android 8.0 up to Android 16**, tested on Android 16, including 64-bit-only phones) via a native **ARM64 + Dynarmic A32** runtime, featuring **60 FPS Mode**, **Native Full-Screen Resolution**, **HD Graphics (Anti-Aliasing & Anisotropic Filtering)**, and a built-in **`★ CHEAT RE4`** in-game overlay!

### Screenshots

See the screenshot gallery above — captured on a real Android phone (landscape) with the `★` overlay button and live FPS counter enabled.

### Credits & Thanks

- **Capcom** — Original developer of *Resident Evil 4 Mobile Edition*.
- **Dynarmic Contributors** — For the ARM32-to-ARM64 JIT (`Dynarmic A32`) runtime powering 32-bit compatibility on modern 64-bit Android devices.

### Key Features

- **Native 64-bit Android Support (`arm64-v8a`)**: Powered by `libre4arm64.so` with **Dynarmic A32**, allowing smooth gameplay even on modern 64-bit-only Android phones.
- **All-in-One APK (No External OBB Required)**: Game assets (`resource00.pak` & `Acv_Sound.bin.png`) are bundled inside a single ~85 MB APK — install and play immediately.
- **Native Screen Resolution & Accurate Touch Mapping**: Renders cleanly at your device's native display resolution with proper touch scaling.
- **Built-in `★ CHEAT RE4` In-Game Overlay (Draggable `↕` & Auto-Saved)**:
  - **Live FPS Counter**: Real-time frame-rate display on screen.
  - **Graphics Quality Presets** *(keeps native screen resolution)*:
    - **Light (`Ringan`)**: AA off, smooth textures, fog off, 60 FPS.
    - **Medium (`Sedang`)**: Crisp textures with 4x Anisotropic filtering, 60 FPS.
    - **High (`Tinggi`)**: Anti-Aliasing + crisp textures with 8x Anisotropic filtering, 60 FPS.
    - **Auto Quality (`Kualitas Otomatis`)**: Dynamically adjusts quality preset based on live FPS.
  - **Individual HD Graphics Toggles**: `Anti-Aliasing`, `HD Textures`, and `60 FPS Mode`.
  - **8 Built-in Cheats + Master Toggle (`All Cheats ON/OFF`)**:
    - `Full Health` (`Darah Penuh`)
    - `Full Ashley Health` (`Darah Ashley Penuh`)
    - `Strong Ashley` (`Ashley Kuat`)
    - `Infinite Ammo` (`Ammo Tak Habis`)
    - `High Weapon Damage` (`Senjata Kuat`)
    - `Laser Stun`
    - `Max PTAS` (`PTAS Maks`)
    - `Fast PTAS Gain` (`PTAS Naik Cepat`)

### How to Use

1. Download **`ResidentEvil4Mobile-v1.3.1.apk`** from **Releases**.
2. Install the APK on your Android 8.0+ (`arm64-v8a`) device.
3. Launch **Resident Evil 4** and play right away — no extra OBB setup needed.
4. Tap the draggable **`★ CHEAT RE4`** overlay button at any time to adjust quality presets, 60 FPS, HD graphics, or cheats.
