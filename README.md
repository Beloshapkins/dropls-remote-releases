<div align="center">

<img src="assets/DroplsRemoteBadge.png" width="96" height="96" alt="Dropls Remote" />

# Dropls Remote

**Fast, private local Wi‑Fi remote desktop & screen control for macOS, Windows, and Linux**
No cloud · No accounts · TLS 1.3 + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app/en/remote/)
[![Latest Release](https://img.shields.io/badge/Release-v0.3.4-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_egui-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)

**[English](#-english)** · [Русский](docs/README.ru.md) · [Беларуская](docs/README.be.md) · [Українська](docs/README.uk.md) · [Deutsch](docs/README.de-DE.md) · [Español](docs/README.es-419.md) · [Português](docs/README.pt-BR.md) · [Bahasa Indonesia](docs/README.id.md) · [한국어](docs/README.ko-KR.md) · [简体中文](docs/README.zh-CN.md) · [繁體中文](docs/README.zh-TW.md)

</div>

---

## 🇬🇧 English

### Latest Release — `v0.3.4`

All desktop versions (**macOS, Windows, Linux**) run on the unified native **Rust core + egui** (instant launch, low latency, no Electron / WebView).

| Platform | Version | Download |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.3.4` | [DroplsRemote-macOS-0.3.4-arm64.dmg](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-macOS-0.3.4-arm64.dmg) (`6.4 MB`) |
| **Windows** (Windows 10/11 x64) | `0.3.4` | [DroplsRemote-Windows-0.3.4-x64-Setup.exe](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Setup.exe) (`4.1 MB`) · [Portable `.exe`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64.exe) (`12 MB`)  · [Store `.appx`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Store.appx) (`5.4 MB`) |
| **Linux** (Ubuntu / Debian x64) | `0.3.4` | [DroplsRemote-Linux-0.3.4-amd64.deb](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.deb) (`7.6 MB`) · [Portable `.tar.gz`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-x64.tar.gz) (`10 MB`)  · [Snap `.snap`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.snap) (`11 MB`) |
| **Checksums** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/SHA256SUMS.txt) |

#### What's new in `v0.3.4`
- **Native Rust rewrite:** macOS, Windows, and Linux builds are now compiled from a unified Rust workspace (`dropls-remote-core` + `egui`), with Electron completely removed.
- **Linux release added:** ready-to-install `.deb` package and portable `.tar.gz` (with `install.sh` / `uninstall.sh`) plus Wayland clipboard support.
- **New Dropls Remote logo** with the dark navy `Remote` badge across macOS (`.icns`), Windows (`.ico`), and Linux (`.png`).
- **Full localization into 11 languages:** Belarusian (`be`), German (`de-DE`), English (`en`), Spanish (`es-419`), Indonesian (`id`), Korean (`ko-KR`), Portuguese (`pt-BR`), Russian (`ru`), Ukrainian (`uk`), Simplified Chinese (`zh-CN`), and Traditional Chinese (`zh-TW`).
- **Dropls-style header controls & smart language toggle:** minimalist eye, language badge (`RU` / `EN` / `CN` / `TW`…), and gear icons matching [Dropls](https://github.com/Beloshapkins/dropls-releases). On the home screen, the quick toggle switches between your system language and English; all 11 languages are available in Settings.
- **One-click “Paste via Dropls”:** when you copy files during an active session, a **Paste via Dropls** button appears right in the top session toolbar and sends them directly to the open remote computer via your running Dropls instance.
- **Multi-monitor bubbles, shared text clipboard, `Cmd -> Ctrl` for Windows & Linux, and live RTT latency badge.**

---

## 🇷🇺 Русский

### Актуальный релиз — `v0.3.4`

Все десктопные версии (**macOS, Windows и Linux**) работают на едином нативном ядре **Rust + egui** (мгновенный запуск, минимальная задержка, без Electron и WebView).

| Платформа | Версия | Скачать |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.3.4` | [DroplsRemote-macOS-0.3.4-arm64.dmg](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-macOS-0.3.4-arm64.dmg) (`6.4 МБ`) |
| **Windows** (Windows 10/11 x64) | `0.3.4` | [DroplsRemote-Windows-0.3.4-x64-Setup.exe](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Setup.exe) (`4.1 МБ`) · [Portable `.exe`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64.exe) (`12 МБ`)  · [Store `.appx`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Store.appx) (`5.4 MB`) |
| **Linux** (Ubuntu / Debian x64) | `0.3.4` | [DroplsRemote-Linux-0.3.4-amd64.deb](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.deb) (`7.6 МБ`) · [Portable `.tar.gz`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-x64.tar.gz) (`10 МБ`)  · [Snap `.snap`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.snap) (`11 MB`) |
| **Контрольные суммы** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/SHA256SUMS.txt) |

#### Что нового в `v0.3.4`
- **Нативное переписывание на Rust:** сборки для macOS, Windows и Linux теперь собираются из единого Rust-проекта (`dropls-remote-core` + `egui`), Electron полностью удалён.
- **Добавлена версия для Linux:** пакет `.deb` и переносимый архив `.tar.gz` (со скриптами `install.sh` / `uninstall.sh`), а также поддержка буфера обмена Wayland.
- **Новое лого Dropls Remote** с тёмно-синей плашкой `Remote` для macOS (`.icns`), Windows (`.ico`) и Linux (`.png`).
- **Полная локализация на 11 языков:** белорусский (`be`), немецкий (`de-DE`), английский (`en`), испанский (`es-419`), индонезийский (`id`), корейский (`ko-KR`), португальский (`pt-BR`), русский (`ru`), украинский (`uk`), упрощённый китайский (`zh-CN`) и традиционный китайский (`zh-TW`).
- **Кнопки шапки в стиле Dropls и умный переключатель языка:** минималистичные иконки глаза, кода языка (`RU` / `EN` / `CN` / `TW`…) и шестерёнки как в [Dropls](https://github.com/Beloshapkins/dropls-releases). На главной переключаются системный и английский языки; все 11 доступны в настройках.
- **Кнопка «Вставить через Dropls»:** если во время сеанса скопировать файлы, в верхней панели появляется кнопка мгновенной отправки этих файлов на открытый компьютер через запущенный Dropls.
- **Пузырьки мониторов, общий текстовый буфер, `Cmd -> Ctrl` для Windows и Linux, а также индикатор отклика RTT.**
