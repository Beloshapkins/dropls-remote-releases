<div align="center">

<img src="../assets/DroplsRemoteBadge.png" width="96" height="96" alt="Dropls Remote" />

# Dropls Remote

**適用於 macOS、Windows 與 Linux 的快速、私密區域網路遠端桌面與控制工具**
無需雲端 · 無需帳號 · TLS 1.3 + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app/en/remote/)
[![Latest Release](https://img.shields.io/badge/Release-v0.3.4-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_egui-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · [Українська](README.uk.md) · [Deutsch](README.de-DE.md) · [Español](README.es-419.md) · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [한국어](README.ko-KR.md) · [简体中文](README.zh-CN.md) · **繁體中文**

</div>

---

### 最新版本 — `v0.3.4`

所有桌面版本（**macOS、Windows、Linux**）皆基於統一的原生 **Rust 核心 + egui** 建構（啟動迅速、低延遲、無 Electron / WebView）。

| 平台 | 版本 | 下載 |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.3.4` | [DroplsRemote-macOS-0.3.4-arm64.dmg](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-macOS-0.3.4-arm64.dmg) (`6.4 MB`) |
| **Windows** (Windows 10/11 x64) | `0.3.4` | [DroplsRemote-Windows-0.3.4-x64-Setup.exe](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Setup.exe) (`4.1 MB`) · [可攜版 `.exe`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64.exe) (`12 MB`)  · [Store `.appx`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Store.appx) (`5.4 MB`) |
| **Linux** (Ubuntu / Debian x64) | `0.3.4` | [DroplsRemote-Linux-0.3.4-amd64.deb](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.deb) (`7.6 MB`) · [可攜版 `.tar.gz`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-x64.tar.gz) (`10 MB`)  · [Snap `.snap`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.snap) (`11 MB`) |
| **校驗碼** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/SHA256SUMS.txt) |

#### `v0.3.4` 更新內容
- **原生 Rust 重寫：** macOS、Windows 與 Linux 版本現已統一至同一個 Rust 工作區（`dropls-remote-core` + `egui`），並徹底移除 Electron。
- **新增 Linux 版本：** 提供 `.deb` 安裝包與可攜版 `.tar.gz`（含 `install.sh` / `uninstall.sh`），並支援 Wayland 剪貼簿。
- **全新 Dropls Remote 圖示：** 為 macOS（`.icns`）、Windows（`.ico`）與 Linux（`.png`）加上深藍色 `Remote` 徽章。
- **完整 11 種語言在地化：** 白俄羅斯語（`be`）、德語（`de-DE`）、英語（`en`）、西班牙語（`es-419`）、印尼語（`id`）、韓語（`ko-KR`）、葡萄牙語（`pt-BR`）、俄語（`ru`）、烏克蘭語（`uk`）、簡體中文（`zh-CN`）與繁體中文（`zh-TW`）。
- **Dropls 風格頂欄圖示：** 與 [Dropls](https://github.com/Beloshapkins/dropls-releases) 一致的眼睛、語言代碼（`TW` / `CN` / `EN`…）與設定圖示。主畫面在系統語言與英文之間切換，設定中可選擇全部 11 種語言。
- **一鍵「透過 Dropls 貼上」：** 工作階段中複製檔案後，頂部工具列會自動出現傳送按鈕，直接透過執行中的 Dropls 將檔案傳送至目前遠端電腦。
- **多螢幕氣泡、共用文字剪貼簿、Windows 與 Linux 的 `Cmd -> Ctrl` 對應以及即時 RTT 延遲顯示。**
