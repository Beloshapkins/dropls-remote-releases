<div align="center">

<img src="../assets/DroplsRemoteBadge.png" width="96" height="96" alt="Dropls Remote" />

# Dropls Remote

**Швидкий і приватний віддалений екран та керування комп'ютерами в локальній мережі для macOS, Windows і Linux**
Без хмари · Без акаунтів · TLS 1.3 + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app/en/remote/)
[![Latest Release](https://img.shields.io/badge/Release-v0.3.4-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_egui-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · **Українська** · [Deutsch](README.de-DE.md) · [Español](README.es-419.md) · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [한국어](README.ko-KR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

</div>

---

### Актуальний реліз — `v0.3.4`

Усі десктопні версії (**macOS, Windows і Linux**) працюють на єдиному нативному ядрі **Rust + egui** (миттєвий запуск, мінімальна затримка, без Electron та WebView).

| Платформа | Версія | Завантажити |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.3.4` | [DroplsRemote-macOS-0.3.4-arm64.dmg](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-macOS-0.3.4-arm64.dmg) (`6.4 МБ`) |
| **Windows** (Windows 10/11 x64) | `0.3.4` | [DroplsRemote-Windows-0.3.4-x64-Setup.exe](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Setup.exe) (`4.1 МБ`) · [Portable `.exe`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64.exe) (`12 МБ`)  · [Store `.appx`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Store.appx) (`5.4 MB`) |
| **Linux** (Ubuntu / Debian x64) | `0.3.4` | [DroplsRemote-Linux-0.3.4-amd64.deb](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.deb) (`7.6 МБ`) · [Portable `.tar.gz`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-x64.tar.gz) (`10 МБ`)  · [Snap `.snap`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.snap) (`11 MB`) |
| **Контрольні суми** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/SHA256SUMS.txt) |

#### Що нового в `v0.3.4`
- **Нативна версія на Rust:** збірки для macOS, Windows і Linux створюються з єдиного Rust-проєкту (`dropls-remote-core` + `egui`), Electron повністю видалено.
- **Додано версію для Linux:** пакет `.deb`, портативний архів `.tar.gz` (`install.sh` / `uninstall.sh`) та підтримка буфера обміну Wayland.
- **Новий логотип Dropls Remote** з темно-синьою плашкою `Remote` для macOS (`.icns`), Windows (`.ico`) і Linux (`.png`).
- **Повна локалізація на 11 мов:** білоруська (`be`), німецька (`de-DE`), англійська (`en`), іспанська (`es-419`), індонезійська (`id`), корейська (`ko-KR`), португальська (`pt-BR`), російська (`ru`), українська (`uk`), спрощена китайська (`zh-CN`) і традиційна китайська (`zh-TW`).
- **Кнопки шапки в стилі Dropls:** іконки ока, коду мови (`UK` / `EN` / `CN` / `TW`…) та шестерні як у [Dropls](https://github.com/Beloshapkins/dropls-releases). На головній перемикаються системна й англійська мови; усі 11 доступні в налаштуваннях.
- **Кнопка «Вставити через Dropls»:** під час копіювання файлів у сеансі на верхній панелі з'являється кнопка миттєвого надсилання файлів на відкритий комп'ютер через запущений Dropls.
- **Бульбашки моніторів, спільний текстовий буфер, `Cmd -> Ctrl` для Windows і Linux та індикатор затримки RTT.**
