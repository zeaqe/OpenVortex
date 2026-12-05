<div align="center">

# OpenVortex

**Unofficial Android Settings & Configuration Utility for VortexSeries Peripherals**

**Bahasa Indonesia** • [English](README.en.md) • [简体中文](README.zh-CN.md)

[![Latest Release](https://img.shields.io/github/v/release/zeaqe/OpenVortex?include_prereleases&label=Release&logo=github&color=8A2BE2&style=for-the-badge)](https://github.com/zeaqe/OpenVortex/releases)

[![Android Build](https://img.shields.io/github/actions/workflow/status/zeaqe/OpenVortex/build.yml?branch=main&label=Android%20Build&logo=android&style=for-the-badge)](#)
[![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026%2B)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)
[![Connection](https://img.shields.io/badge/USB--C%20OTG-2.4GHz%20Dongle-0078D4?style=for-the-badge&logo=usb&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT-F7DF1E?style=for-the-badge)](LICENSE)

*Aplikasi pengaturan tidak resmi untuk mengelola konfigurasi, profil, dan memori internal (on-board) perangkat VortexSeries langsung dari HP atau Tablet Android tanpa perlu PC.*

[Unduh APK (Releases)](https://github.com/zeaqe/OpenVortex/releases) • [Kompatibilitas Perangkat](#kompatibilitas-perangkat) • [Rencana Pengembangan](#rencana-pengembangan) • [Cara Penggunaan](#cara-penggunaan)

</div>

---

## Fitur Utama

- **Koneksi Langsung via Android** — Mengatur perangkat melalui kabel USB-C maupun *receiver* 2.4GHz menggunakan adapter OTG.
- **Simpan ke Memori Internal (On-Board)** — Konfigurasi tertanam langsung di *chip* perangkat; setelah diatur, perangkat dapat kembali dipakai di mode **Bluetooth** atau perangkat lain dengan pengaturan baru.
- **Kalibrasi Sensor & DPI** — Pengaturan hingga 6 tingkat DPI, *Angle Snapping*, *Ripple Control*, serta *LOD* & *Motion Sync* (pada varian yang mendukung).
- **Polling Rate & Waktu Respons** — Penyesuaian *polling rate* (`125Hz` – `1000Hz`) dan *debounce time* (`2ms` – `16ms`).
- **Kustomisasi Tombol & Keymap** — Pemetaan ulang fungsi tombol dan tombol pintas sesuai tata letak masing-masing seri.
- **Manajemen Multi-Profil** — Mendukung pembacaan dan penyimpanan hingga **4 profil on-board**.

---

## Kompatibilitas Perangkat

| Tipe Perangkat | Seri / Model | Chipset (MCU) | Koneksi | Status | Catatan |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Mouse** | **IGNIX F7 V2** | Broadcom BK3633 | USB-C & 2.4GHz | 🟢 **Supported** | Penuh (DPI, Hz, Debounce, Keymap, Read Config) |
| **Mouse** | **IGNIX F7 PRO V2** | Broadcom BK3633 | USB-C & 2.4GHz | 🟢 **Supported** | Mendukung skala 42K DPI, LOD 1/2mm, & Motion Sync |
| **Mouse** | **IGNIX F1 V2 / F3 V2 / F5 V2** | Broadcom BK3633 | USB-C & 2.4GHz | 🟢 **Supported** | Penuh dengan penyesuaian tata letak tombol DPI |
| **Mouse** | **IGNIX R1 V2** | Broadcom BK3633 | USB-C & 2.4GHz | 🟢 **Supported** | Penuh (otomatis menyesuaikan tombol samping) |
| **Mouse** | **IGNIX V1 & PRO Series** | Broadcom BK3633 | USB-C & 2.4GHz | 🟡 **Experimental** | Satu basis protokol; perlu verifikasi PID & *keymap* |
| **Mouse** | **LUMI Series (G1 / G5)** | Broadcom BK3633 | USB-C & 2.4GHz | 🟡 **Experimental** | Berbagi arsitektur protokol; mode manual tersedia |
| **Mouse** | **INNO Series (X1 / X2 / X3 / X3 Pro)** | Nordic nRF52/54 | USB-C & 2.4GHz | 🟠 **In Development** | Menggunakan modul protokol Nordic (dalam pengerjaan) |
| **Keyboard** | **VortexSeries Mechanical Series** | USB HID / Custom | USB-C OTG | 🚧 **Planned** | Rencana pengembangan modul *keymap*, *FN layer*, & *macro* |

> **Keterangan Status:**
> * 🟢 **Supported:** Sudah dipetakan dan siap digunakan.
> * 🟡 **Experimental:** Menggunakan basis *chipset* yang sama, namun masih membutuhkan pengujian lanjutan pada sebagian fitur.
> * 🟠 **In Development:** Sedang dalam tahap pengembangan modul protokol baru.
> * 🚧 **Planned:** Masuk dalam rencana ekspansi fitur berikutnya.

---

## Rencana Pengembangan

- [x] **Dukungan Penuh Seri IGNIX V2:** Pengaturan DPI, *polling rate*, *debounce*, pemetaan tombol, dan pembacaan konfigurasi aktif.
- [ ] **Verifikasi Seri IGNIX V1 & LUMI:** Penambahan deteksi otomatis untuk generasi pertama dan seri LUMI.
- [ ] **Dukungan Seri INNO (Nordic Engine):** Integrasi protokol baru untuk seri INNO X2 / X3 / X3 Pro (termasuk opsi 8K *polling rate*).
- [ ] **⌨️ Modul Pengaturan Keyboard *(Tahap Riset)*:** Penambahan fitur pengaturan *key remapping*, *FN layer*, *debounce*, dan *macro* untuk keyboard mekanikal VortexSeries via USB OTG.
- [ ] **Ekspor & Impor Profil:** Simpan dan pulihkan cadangan pengaturan perangkat dalam format `.json`.

---

## Cara Penggunaan

1. Unduh file `.apk` terbaru melalui halaman **[Releases](https://github.com/zeaqe/OpenVortex/releases)** dan pasang di perangkat Android.
2. Sambungkan perangkat ke HP atau Tablet Android menggunakan **kabel USB-C to USB-C** atau **dongle 2.4GHz via adapter OTG**. *(Penulisan ke memori internal tidak dapat dilakukan melalui Bluetooth).*
3. Buka aplikasi **OpenVortex**, ketuk **Scan & Hubungkan**, lalu izinkan akses USB saat diminta sistem Android.
4. Ketuk **Baca Config** untuk memuat pengaturan yang sedang tersimpan di perangkat.
5. Ubah pengaturan sesuai kebutuhan, lalu tekan **Simpan**.
6. Lepaskan kabel/dongle — pengaturan sudah tersimpan di memori internal perangkat dan tetap aktif saat dipakai di mode **Bluetooth** maupun perangkat lain.

---

## Build Mandiri (GitHub Actions)

1. *Fork* repositori ini ke akun GitHub kamu.
2. Buka tab **Actions** → pilih workflow **Build Android APK** → klik **Run workflow**.
3. Setelah selesai, unduh file `.apk` pada bagian **Artifacts**.

---

## Disclaimer

**OpenVortex** adalah aplikasi utilitas tidak resmi (*unofficial*) yang dibuat secara independen. Proyek ini **tidak berafiliasi, tidak disponsori, dan tidak didukung secara resmi oleh VortexSeries** maupun pemegang merek dagang terkait. Seluruh nama merek dan produk yang tercantum adalah milik masing-masing pemiliknya dan digunakan hanya untuk keterangan kompatibilitas perangkat.

---

## 📄 Lisensi

Proyek ini dirilis di bawah lisensi **MIT License** — lihat file [`LICENSE`](LICENSE) untuk detailnya.
