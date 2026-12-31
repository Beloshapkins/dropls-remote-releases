<div align="center">

<img src="../assets/DroplsRemoteBadge.png" width="96" height="96" alt="Dropls Remote" />

# Dropls Remote

**Хуткі і прыватны аддалены экран і кіраванне камп'ютарамі ў лакальнай сетцы для macOS, Windows і Linux**
Без воблака · Без акаўнтаў · TLS 1.3 + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app/en/remote/)
[![Latest Release](https://img.shields.io/badge/Release-v0.3.4-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_egui-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)

[English](../README.md) · [Русский](README.ru.md) · **Беларуская** · [Українська](README.uk.md) · [Deutsch](README.de-DE.md) · [Español](README.es-419.md) · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [한국어](README.ko-KR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

</div>

---

### Актуальны рэліз — `v0.3.4`

Усе дэсктопныя версіі (**macOS, Windows і Linux**) працуюць на адзіным натыўным ядры **Rust + egui** (імгненны запуск, мінімальная затрымка, без Electron і WebView).

| Платформа | Версія | Спампаваць |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.3.4` | [DroplsRemote-macOS-0.3.4-arm64.dmg](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-macOS-0.3.4-arm64.dmg) (`6.4 МБ`) |
| **Windows** (Windows 10/11 x64) | `0.3.4` | [DroplsRemote-Windows-0.3.4-x64-Setup.exe](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Setup.exe) (`4.1 МБ`) · [Portable `.exe`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64.exe) (`12 МБ`)  · [Store `.appx`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Store.appx) (`5.4 MB`) |
| **Linux** (Ubuntu / Debian x64) | `0.3.4` | [DroplsRemote-Linux-0.3.4-amd64.deb](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.deb) (`7.6 МБ`) · [Portable `.tar.gz`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-x64.tar.gz) (`10 МБ`)  · [Snap `.snap`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.snap) (`11 MB`) |
| **Кантрольныя сумы** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/SHA256SUMS.txt) |

#### Што новага ў `v0.3.4`
- **Натыўная версія на Rust:** зборкі для macOS, Windows і Linux збіраюцца з адзінага Rust-праекта (`dropls-remote-core` + `egui`), Electron цалкам выдалены.
- **Дададзена версія для Linux:** пакет `.deb`, партатыўны архіў `.tar.gz` (`install.sh` / `uninstall.sh`) і падтрымка буфера абмену Wayland.
- **Новы лагатып Dropls Remote** з цёмна-сіняй плашкай `Remote` для macOS (`.icns`), Windows (`.ico`) і Linux (`.png`).
- **Поўная лакалізацыя на 11 моў:** беларуская (`be`), нямецкая (`de-DE`), англійская (`en`), іспанская (`es-419`), інданезійская (`id`), карэйская (`ko-KR`), партугальская (`pt-BR`), руская (`ru`), украінская (`uk`), спрошчаная кітайская (`zh-CN`) і традыцыйная кітайская (`zh-TW`).
- **Кнопкі шапкі ў стылі Dropls:** іконкі вока, кода мовы (`BE` / `EN` / `CN` / `TW`…) і шасцярні як у [Dropls](https://github.com/Beloshapkins/dropls-releases). На галоўнай пераключаюцца сістэмная і англійская мовы; усе 11 даступныя ў наладах.
- **Кнопка «Уставіць праз Dropls»:** пры капіраванні файлаў падчас сеансу ў верхняй панэлі з'яўляецца кнопка адпраўкі іх на адкрыты камп'ютар праз запушчаны Dropls.
- **Бурбалкі манітораў, агульны тэкставы буфер, `Cmd -> Ctrl` для Windows і Linux і індыкатар затрымкі RTT.**
