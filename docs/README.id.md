<div align="center">

<img src="../assets/DroplsRemoteBadge.png" width="96" height="96" alt="Dropls Remote" />

# Dropls Remote

**Layar jarak jauh dan kendali komputer yang cepat dan privat di jaringan lokal untuk macOS, Windows, dan Linux**
Tanpa cloud · Tanpa akun · TLS 1.3 + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app/en/remote/)
[![Latest Release](https://img.shields.io/badge/Release-v0.3.4-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_egui-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · [Українська](README.uk.md) · [Deutsch](README.de-DE.md) · [Español](README.es-419.md) · [Português](README.pt-BR.md) · **Bahasa Indonesia** · [한국어](README.ko-KR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

</div>

---

### Rilis Terbaru — `v0.3.4`

Semua versi desktop (**macOS, Windows, Linux**) berjalan di inti native **Rust + egui** terpadu (buka instan, latensi rendah, tanpa Electron maupun WebView).

| Platform | Versi | Unduh |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.3.4` | [DroplsRemote-macOS-0.3.4-arm64.dmg](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-macOS-0.3.4-arm64.dmg) (`6.4 MB`) |
| **Windows** (Windows 10/11 x64) | `0.3.4` | [DroplsRemote-Windows-0.3.4-x64-Setup.exe](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Setup.exe) (`4.1 MB`) · [Portabel `.exe`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64.exe) (`12 MB`)  · [Store `.appx`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Store.appx) (`5.4 MB`) |
| **Linux** (Ubuntu / Debian x64) | `0.3.4` | [DroplsRemote-Linux-0.3.4-amd64.deb](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.deb) (`7.6 MB`) · [Portabel `.tar.gz`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-x64.tar.gz) (`10 MB`)  · [Snap `.snap`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.snap) (`11 MB`) |
| **Checksum** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/SHA256SUMS.txt) |

#### Yang baru di `v0.3.4`
- **Dibangun ulang dengan Rust native:** build macOS, Windows, dan Linux kini berasal dari satu workspace Rust (`dropls-remote-core` + `egui`); Electron telah dihapus sepenuhnya.
- **Dukungan Linux:** paket `.deb`, arsip portabel `.tar.gz` (`install.sh` / `uninstall.sh`), dan dukungan papan klip Wayland.
- **Logo baru Dropls Remote** dengan lencana `Remote` biru gelap untuk macOS (`.icns`), Windows (`.ico`), dan Linux (`.png`).
- **Lokalisasi penuh ke 11 bahasa:** Belarusia (`be`), Jerman (`de-DE`), Inggris (`en`), Spanyol (`es-419`), Indonesia (`id`), Korea (`ko-KR`), Portugis (`pt-BR`), Rusia (`ru`), Ukraina (`uk`), Tionghoa Sederhana (`zh-CN`), dan Tionghoa Tradisional (`zh-TW`).
- **Tombol header bergaya Dropls:** ikon mata, kode bahasa (`ID` / `EN` / `CN` / `TW`…), dan roda gigi seperti di [Dropls](https://github.com/Beloshapkins/dropls-releases). Beranda beralih antara bahasa sistem dan Inggris; semua 11 bahasa tersedia di Pengaturan.
- **Tombol “Tempel lewat Dropls”:** saat menyalin file selama sesi aktif, tombol muncul di bilah atas untuk langsung mengirim file tersebut ke komputer jarak jauh melalui Dropls.
- **Gelembung monitor, papan klip teks bersama, `Cmd -> Ctrl` untuk Windows & Linux, serta indikator latensi RTT.**
