<div align="center">

<img src="../assets/DroplsRemoteBadge.png" width="96" height="96" alt="Dropls Remote" />

# Dropls Remote

**适用于 macOS、Windows 和 Linux 的快速、私密局域网远程桌面与控制工具**
无需云端 · 无需账号 · TLS 1.3 + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app/en/remote/)
[![Latest Release](https://img.shields.io/badge/Release-v0.3.4-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_egui-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · [Українська](README.uk.md) · [Deutsch](README.de-DE.md) · [Español](README.es-419.md) · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [한국어](README.ko-KR.md) · **简体中文** · [繁體中文](README.zh-TW.md)

</div>

---

### 最新版本 — `v0.3.4`

所有桌面版本（**macOS、Windows、Linux**）均基于统一的原生 **Rust 核心 + egui** 构建（启动迅速、低延迟、无 Electron / WebView）。

| 平台 | 版本 | 下载 |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.3.4` | [DroplsRemote-macOS-0.3.4-arm64.dmg](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-macOS-0.3.4-arm64.dmg) (`6.4 MB`) |
| **Windows** (Windows 10/11 x64) | `0.3.4` | [DroplsRemote-Windows-0.3.4-x64-Setup.exe](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Setup.exe) (`4.1 MB`) · [便携版 `.exe`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64.exe) (`12 MB`)  · [Store `.appx`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Store.appx) (`5.4 MB`) |
| **Linux** (Ubuntu / Debian x64) | `0.3.4` | [DroplsRemote-Linux-0.3.4-amd64.deb](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.deb) (`7.6 MB`) · [便携版 `.tar.gz`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-x64.tar.gz) (`10 MB`)  · [Snap `.snap`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.snap) (`11 MB`) |
| **校验和** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/SHA256SUMS.txt) |

#### `v0.3.4` 更新内容
- **原生 Rust 重写：** macOS、Windows 和 Linux 构建现已统一到同一个 Rust 工作区（`dropls-remote-core` + `egui`），并彻底移除 Electron。
- **新增 Linux 版本：** 提供 `.deb` 安装包与便携版 `.tar.gz`（含 `install.sh` / `uninstall.sh`），并支持 Wayland 剪贴板。
- **全新 Dropls Remote 图标：** 为 macOS（`.icns`）、Windows（`.ico`）和 Linux（`.png`）加入深蓝色 `Remote` 徽章。
- **完整 11 种语言本地化：** 白俄罗斯语（`be`）、德语（`de-DE`）、英语（`en`）、西班牙语（`es-419`）、印尼语（`id`）、韩语（`ko-KR`）、葡萄牙语（`pt-BR`）、俄语（`ru`）、乌克兰语（`uk`）、简体中文（`zh-CN`）和繁体中文（`zh-TW`）。
- **Dropls 风格顶栏图标：** 与 [Dropls](https://github.com/Beloshapkins/dropls-releases) 一致的眼睛、语言代码（`CN` / `TW` / `EN`…）和设置图标。主界面在系统语言与英文之间切换，设置中可选择全部 11 种语言。
- **一键“通过 Dropls 粘贴”：** 会话中复制文件后，顶部工具栏会自动出现发送按钮，直接通过运行中的 Dropls 将文件发送到当前远程电脑。
- **多显示器气泡、共享文本剪贴板、Windows 与 Linux 的 `Cmd -> Ctrl` 映射以及实时 RTT 延迟显示。**
