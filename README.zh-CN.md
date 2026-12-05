<div align="center">

# OpenVortex

**Unofficial Android Settings & Configuration Utility for VortexSeries Peripherals**

[Bahasa Indonesia](README.md) • [English](README.en.md) • **简体中文**

[![Latest Release](https://img.shields.io/github/v/release/zeaqe/OpenVortex?include_prereleases&label=Release&logo=github&color=8A2BE2&style=for-the-badge)](https://github.com/zeaqe/OpenVortex/releases)

[![Android Build](https://img.shields.io/github/actions/workflow/status/zeaqe/OpenVortex/build.yml?branch=main&label=Android%20Build&logo=android&style=for-the-badge)](#)
[![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026%2B)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)
[![Connection](https://img.shields.io/badge/USB--C%20OTG-2.4GHz%20Dongle-0078D4?style=for-the-badge&logo=usb&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT-F7DF1E?style=for-the-badge)](LICENSE)

*无需电脑，直接通过 Android 手机或平板管理 VortexSeries 外设的参数配置、配置文件及板载内存（On-Board）的非官方实用工具。*

[下载 APK (Releases)](https://github.com/zeaqe/OpenVortex/releases) • [设备兼容性](#设备兼容性) • [开发路线图](#开发路线图) • [使用说明](#使用说明)

</div>

---

## 核心功能

- **Android 直连控制** — 通过 USB-C 数据线或配合 OTG 转接头连接 2.4GHz 接收器进行配置。
- **写入板载内存 (On-Board)** — 参数直接写入设备主控芯片；保存后切换回 **蓝牙模式** 或连接其他设备时，新设置依然有效。
- **传感器与 DPI 校准** — 支持最多 6 档 DPI 调节、直线修正 (*Angle Snapping*)、波纹控制 (*Ripple Control*)，以及 *LOD 静默高度* 与 *Motion Sync*（仅限支持型号）。
- **回报率与响应延迟** — 支持调节轮询率/回报率（`125Hz` – `1000Hz`）及按键防抖延迟（`2ms` – `16ms`）。
- **按键与键值自定义** — 根据不同系列的按键布局重新映射按键功能与快捷键。
- **多配置文件管理** — 支持读取与保存最多 **4 组板载配置文件**。

---

## 设备兼容性

| 设备类型 | 系列 / 型号 | 主控芯片 (MCU) | 连接方式 | 支持状态 | 备注说明 |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **鼠标** | **IGNIX F7 V2** | Broadcom BK3633 | USB-C & 2.4GHz | 🟢 **Supported** | 完整支持（DPI、回报率、防抖、改键、读取配置） |
| **鼠标** | **IGNIX F7 PRO V2** | Broadcom BK3633 | USB-C & 2.4GHz | 🟢 **Supported** | 支持 42K DPI 刻度、1/2mm LOD 及 Motion Sync |
| **鼠标** | **IGNIX F1 V2 / F3 V2 / F5 V2** | Broadcom BK3633 | USB-C & 2.4GHz | 🟢 **Supported** | 完整支持（自动适配各型号 DPI 按键布局） |
| **鼠标** | **IGNIX R1 V2** | Broadcom BK3633 | USB-C & 2.4GHz | 🟢 **Supported** | 完整支持（自动适配侧键映射位置） |
| **鼠标** | **IGNIX V1 & PRO 系列** | Broadcom BK3633 | USB-C & 2.4GHz | 🟡 **Experimental** | 同属 Broadcom 协议基础，需验证 PID 与 *keymap* |
| **鼠标** | **LUMI 系列 (G1 / G5)** | Broadcom BK3633 | USB-C & 2.4GHz | 🟡 **Experimental** | 共享底层协议架构，支持手动模式选择 |
| **鼠标** | **INNO 系列 (X1 / X2 / X3 / X3 Pro)** | Nordic nRF52/54 | USB-C & 2.4GHz | 🟠 **In Development** | 采用 Nordic 协议模块（正在开发中） |
| **键盘** | **VortexSeries 机械键盘系列** | USB HID / Custom | USB-C OTG | 🚧 **Planned** | 计划开发改键 (*keymap*)、*FN 层* 与宏命令模块 |

> **状态说明：**
> * 🟢 **Supported：** 已完成协议适配，可正常使用。
> * 🟡 **Experimental：** 采用相同芯片基础，但部分功能仍需进一步测试验证。
> * 🟠 **In Development：** 新协议模块正在开发中。
> * 🚧 **Planned：** 已列入后续功能扩展计划。

---

## 开发路线图

- [x] **IGNIX V2 全系列支持：** 支持 DPI 档位、回报率、按键防抖、按键重映射及读取当前激活配置。
- [ ] **IGNIX V1 与 LUMI 系列验证：** 为初代 IGNIX 及 LUMI 型号添加自动识别。
- [ ] **INNO 系列支持 (Nordic Engine)：** 集成适用于 INNO X2 / X3 / X3 Pro 的新协议（含 8K 回报率支持）。
- [ ] **键盘设置模块 *(调研阶段)*：** 通过 USB OTG 为 VortexSeries 机械键盘提供改键、*FN 层*、防抖及宏命令配置。
- [ ] **配置文件导入与导出：** 支持将设备配置备份为 `.json` 文件或从文件恢复。

---

## 使用说明

1. 前往 **[Releases](https://github.com/zeaqe/OpenVortex/releases)** 页面下载最新版 `.apk` 安装包并安装到 Android 设备。
2. 使用 **USB-C 转 USB-C 数据线** 或通过 **OTG 转接头连接 2.4GHz 接收器** 将外设接入手机或平板。*（无法通过蓝牙模式写入板载内存）。*
3. 打开 **OpenVortex** 应用，点击 **Scan & Hubungkan**（扫描并连接），并在系统弹窗中授予 USB 访问权限。
4. 点击 **Baca Config**（读取配置）以加载设备当前保存的参数。
5. 根据需要调整各项参数，然后点击 **Simpan**（保存）。
6. 拔下数据线或接收器 — 参数已保存至设备板载内存，切换至 **蓝牙模式** 或连接其他设备时依然生效。

---

## 自行构建 (GitHub Actions)

1. 将本仓库 *Fork* 到你的 GitHub 账号下。
2. 进入 **Actions** 标签页 → 选择 **Build Android APK** 工作流 → 点击 **Run workflow**。
3. 构建完成后，在 **Artifacts** 区域下载生成的 `.apk` 文件。

---

## 免责声明

**OpenVortex** 是一款独立开发的非官方（*unofficial*）设置工具。本项目**与 VortexSeries 或相关商标持有者没有任何关联、赞助或官方背书关系**。文中提及的所有品牌及产品名称均归其各自所有者所有，仅用于标识硬件兼容性。

---

## 📄 许可证

本项目基于 **MIT License** 协议发布 — 详情请参阅 [`LICENSE`](LICENSE) 文件。
