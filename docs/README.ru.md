<div align="center">

<img src="../assets/DroplsRemoteBadge.png" width="96" height="96" alt="Dropls Remote" />

# Dropls Remote

**Быстрый и приватный удалённый экран и управление компьютерами в локальной сети для macOS, Windows и Linux**
Без облака · Без аккаунтов · TLS 1.3 + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app/en/remote/)
[![Latest Release](https://img.shields.io/badge/Release-v0.3.0-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.0)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_egui-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.0)

[English](../README.md) · **Русский** · [Беларуская](README.be.md) · [Українська](README.uk.md) · [Deutsch](README.de-DE.md) · [Español](README.es-419.md) · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [한국어](README.ko-KR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

</div>

---

### Актуальный релиз — `v0.3.0`

Все десктопные версии (**macOS, Windows и Linux**) работают на едином нативном ядре **Rust + egui** (мгновенный запуск, минимальная задержка, без Electron и WebView).

| Платформа | Версия | Скачать |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.3.0` | [DroplsRemote-macOS-0.3.0-arm64.dmg](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.0/DroplsRemote-macOS-0.3.0-arm64.dmg) (`6.3 МБ`) |
| **Windows** (Windows 10/11 x64) | `0.3.0` | [DroplsRemote-Windows-0.3.0-x64-Setup.exe](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.0/DroplsRemote-Windows-0.3.0-x64-Setup.exe) (`4.1 МБ`) · [Portable `.exe`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.0/DroplsRemote-Windows-0.3.0-x64.exe) (`11 МБ`) |
| **Linux** (Ubuntu / Debian x64) | `0.3.0` | [DroplsRemote-Linux-0.3.0-amd64.deb](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.0/DroplsRemote-Linux-0.3.0-amd64.deb) (`6.6 МБ`) · [Portable `.tar.gz`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.0/DroplsRemote-Linux-0.3.0-x64.tar.gz) (`8.6 МБ`) |
| **Контрольные суммы** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.0/SHA256SUMS.txt) |

#### Что нового в `v0.3.0`
- **Нативное переписывание на Rust:** сборки для macOS, Windows и Linux теперь собираются из единого Rust-проекта (`dropls-remote-core` + `egui`), Electron полностью удалён.
- **Добавлена версия для Linux:** пакет `.deb` и переносимый архив `.tar.gz` (со скриптами `install.sh` / `uninstall.sh`), а также поддержка буфера обмена Wayland.
- **Новое лого Dropls Remote** с тёмно-синей плашкой `Remote` для macOS (`.icns`), Windows (`.ico`) и Linux (`.png`).
- **Полная локализация на 11 языков:** белорусский (`be`), немецкий (`de-DE`), английский (`en`), испанский (`es-419`), индонезийский (`id`), корейский (`ko-KR`), португальский (`pt-BR`), русский (`ru`), украинский (`uk`), упрощённый китайский (`zh-CN`) и традиционный китайский (`zh-TW`).
- **Кнопки шапки в стиле Dropls и умный переключатель языка:** минималистичные иконки глаза, кода языка (`RU` / `EN` / `CN` / `TW`…) и шестерёнки как в [Dropls](https://github.com/Beloshapkins/dropls-releases). На главной переключаются системный и английский языки; все 11 доступны в настройках.
- **Кнопка «Вставить через Dropls»:** если во время сеанса скопировать файлы, в верхней панели появляется кнопка мгновенной отправки этих файлов на открытый компьютер через запущенный Dropls.
- **Пузырьки мониторов, общий текстовый буфер, `Cmd -> Ctrl` для Windows и Linux, а также индикатор отклика RTT.**
