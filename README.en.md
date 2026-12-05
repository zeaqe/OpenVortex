<div align="center">

# OpenVortex

**Unofficial Android Settings & Configuration Utility for VortexSeries Peripherals**

[Bahasa Indonesia](README.md) • **English** • [简体中文](README.zh-CN.md)

[![Latest Release](https://img.shields.io/github/v/release/zeaqe/OpenVortex?include_prereleases&label=Release&logo=github&color=8A2BE2&style=for-the-badge)](https://github.com/zeaqe/OpenVortex/releases)

[![Android Build](https://img.shields.io/github/actions/workflow/status/zeaqe/OpenVortex/build.yml?branch=main&label=Android%20Build&logo=android&style=for-the-badge)](#)
[![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026%2B)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)
[![Connection](https://img.shields.io/badge/USB--C%20OTG-2.4GHz%20Dongle-0078D4?style=for-the-badge&logo=usb&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT-F7DF1E?style=for-the-badge)](LICENSE)

*An unofficial settings utility to manage configurations, profiles, and on-board memory for VortexSeries peripherals directly from your Android phone or tablet without a PC.*

[Download APK (Releases)](https://github.com/zeaqe/OpenVortex/releases) • [Device Compatibility](#device-compatibility) • [Roadmap](#roadmap) • [How to Use](#how-to-use)

</div>

---

## Key Features

- **Direct Android Connection** — Configure your device via a USB-C cable or a 2.4GHz wireless receiver using an OTG adapter.
- **On-Board Memory Storage** — Settings are written directly to the device chip; once configured, you can switch back to **Bluetooth** mode or another device with your custom settings intact.
- **Sensor & DPI Calibration** — Customize up to 6 DPI stages, *Angle Snapping*, *Ripple Control*, plus *LOD* & *Motion Sync* (on supported models).
- **Polling Rate & Response Time** — Adjust *polling rate* (`125Hz` – `1000Hz`) and *debounce time* (`2ms` – `16ms`).
- **Button & Keymap Customization** — Remap button functions and shortcuts tailored to each series layout.
- **Multi-Profile Management** — Read from and write to up to **4 on-board profiles**.

---

## Device Compatibility

| Device Type | Series / Model | Chipset (MCU) | Connection | Status | Notes |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Mouse** | **IGNIX F7 V2** | Broadcom BK3633 | USB-C & 2.4GHz | 🟢 **Supported** | Full support (DPI, Hz, Debounce, Keymap, Read Config) |
| **Mouse** | **IGNIX F7 PRO V2** | Broadcom BK3633 | USB-C & 2.4GHz | 🟢 **Supported** | Supports 42K DPI scaling, 1/2mm LOD, & Motion Sync |
| **Mouse** | **IGNIX F1 V2 / F3 V2 / F5 V2** | Broadcom BK3633 | USB-C & 2.4GHz | 🟢 **Supported** | Full support with model-specific DPI button layout |
| **Mouse** | **IGNIX R1 V2** | Broadcom BK3633 | USB-C & 2.4GHz | 🟢 **Supported** | Full support (automatically adjusts side buttons) |
| **Mouse** | **IGNIX V1 & PRO Series** | Broadcom BK3633 | USB-C & 2.4GHz | 🟡 **Experimental** | Shares protocol base; requires PID & *keymap* verification |
| **Mouse** | **LUMI Series (G1 / G5)** | Broadcom BK3633 | USB-C & 2.4GHz | 🟡 **Experimental** | Shares protocol architecture; manual mode available |
| **Mouse** | **INNO Series (X1 / X2 / X3 / X3 Pro)** | Nordic nRF52/54 | USB-C & 2.4GHz | 🟠 **In Development** | Uses Nordic protocol module (work in progress) |
| **Keyboard** | **VortexSeries Mechanical Series** | USB HID / Custom | USB-C OTG | 🚧 **Planned** | Planned development for *keymap*, *FN layer*, & *macro* |

> **Status Legend:**
> * 🟢 **Supported:** Fully mapped and ready to use.
> * 🟡 **Experimental:** Shares the same chipset base, but requires further testing on certain features.
> * 🟠 **In Development:** New protocol module is currently under development.
> * 🚧 **Planned:** Scheduled for future feature expansion.

---

## Roadmap

- [x] **Full IGNIX V2 Series Support:** DPI stages, *polling rate*, *debounce*, button remapping, and reading active configurations.
- [ ] **IGNIX V1 & LUMI Verification:** Add automatic detection for first-generation IGNIX and LUMI models.
- [ ] **INNO Series Support (Nordic Engine):** Integrate the new protocol for INNO X2 / X3 / X3 Pro (including 8K *polling rate* support).
- [ ] **Keyboard Settings Module *(Research Phase)*:** Add *key remapping*, *FN layer*, *debounce*, and *macro* settings for VortexSeries mechanical keyboards via USB OTG.
- [ ] **Profile Export & Import:** Save and restore device configuration backups in `.json` format.

---

## How to Use

1. Download the latest `.apk` from the **[Releases](https://github.com/zeaqe/OpenVortex/releases)** page and install it on your Android device.
2. Connect your peripheral to your Android phone or tablet using a **USB-C to USB-C cable** or a **2.4GHz dongle via an OTG adapter**. *(Writing to on-board memory cannot be performed over Bluetooth).*
3. Open **OpenVortex**, tap **Scan & Hubungkan** (Scan & Connect), and grant Android USB access when prompted.
4. Tap **Baca Config** (Read Config) to load the settings currently stored on your device.
5. Adjust your settings as needed and tap **Simpan** (Save).
6. Disconnect the cable/dongle — your settings are saved in the device's on-board memory and remain active when used in **Bluetooth** mode or on other devices.

---

## Self-Build (GitHub Actions)

1. *Fork* this repository to your GitHub account.
2. Open the **Actions** tab → select the **Build Android APK** workflow → click **Run workflow**.
3. Once completed, download the `.apk` file under the **Artifacts** section.

---

## Disclaimer

**OpenVortex** is an independent, *unofficial* settings utility. This project is **not affiliated with, sponsored by, or officially endorsed by VortexSeries** or any related trademark holders. All brand and product names mentioned belong to their respective owners and are used solely to indicate hardware compatibility.

---

## 📄 License

This project is released under the **MIT License** — see the [`LICENSE`](LICENSE) file for details.
