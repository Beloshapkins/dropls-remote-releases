<div align="center">

<img src="../assets/DroplsRemoteBadge.png" width="96" height="96" alt="Dropls Remote" />

# Dropls Remote

**Schneller, privater Remote-Desktop und Bildschirmsteuerung im lokalen Netzwerk für macOS, Windows und Linux**
Ohne Cloud · Ohne Konten · TLS 1.3 + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app/en/remote/)
[![Latest Release](https://img.shields.io/badge/Release-v0.3.4-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_egui-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · [Українська](README.uk.md) · **Deutsch** · [Español](README.es-419.md) · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [한국어](README.ko-KR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

</div>

---

### Aktuelle Version — `v0.3.4`

Alle Desktop-Versionen (**macOS, Windows, Linux**) nutzen den gemeinsamen nativen **Rust-Kern + egui** (schneller Start, geringe Latenz, ohne Electron oder WebView).

| Plattform | Version | Download |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.3.4` | [DroplsRemote-macOS-0.3.4-arm64.dmg](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-macOS-0.3.4-arm64.dmg) (`6.4 MB`) |
| **Windows** (Windows 10/11 x64) | `0.3.4` | [DroplsRemote-Windows-0.3.4-x64-Setup.exe](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Setup.exe) (`4.1 MB`) · [Portable `.exe`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64.exe) (`12 MB`)  · [Store `.appx`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Store.appx) (`5.4 MB`) |
| **Linux** (Ubuntu / Debian x64) | `0.3.4` | [DroplsRemote-Linux-0.3.4-amd64.deb](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.deb) (`7.6 MB`) · [Portable `.tar.gz`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-x64.tar.gz) (`10 MB`)  · [Snap `.snap`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.snap) (`11 MB`) |
| **Prüfsummen** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/SHA256SUMS.txt) |

#### Was ist neu in `v0.3.4`
- **Native Rust-Implementierung:** macOS, Windows und Linux werden aus einem gemeinsamen Rust-Workspace (`dropls-remote-core` + `egui`) gebaut; Electron wurde vollständig entfernt.
- **Linux-Version hinzugefügt:** `.deb`-Paket, portables `.tar.gz` (`install.sh` / `uninstall.sh`) sowie Wayland-Zwischenablage.
- **Neues Dropls-Remote-Logo** mit dunkelblauem `Remote`-Badge für macOS (`.icns`), Windows (`.ico`) und Linux (`.png`).
- **Vollständige Lokalisierung in 11 Sprachen:** Belarussisch (`be`), Deutsch (`de-DE`), Englisch (`en`), Spanisch (`es-419`), Indonesisch (`id`), Koreanisch (`ko-KR`), Portugiesisch (`pt-BR`), Russisch (`ru`), Ukrainisch (`uk`), vereinfachtes Chinesisch (`zh-CN`) und traditionelles Chinesisch (`zh-TW`).
- **Kopfzeilen-Icons im Dropls-Stil:** Auge, Sprachkürzel (`DE` / `EN` / `CN` / `TW`…) und Zahnrad wie in [Dropls](https://github.com/Beloshapkins/dropls-releases). Auf dem Startbildschirm wird zwischen Systemsprache und Englisch umgeschaltet; alle 11 Sprachen sind in den Einstellungen verfügbar.
- **Ein-Klick-Schaltfläche „Über Dropls einfügen“:** beim Kopieren von Dateien während einer Sitzung erscheint in der oberen Leiste eine Schaltfläche, um sie direkt über Dropls an den geöffneten Computer zu senden.
- **Monitor-Blasen, geteilte Text-Zwischenablage, `Cmd -> Ctrl` für Windows & Linux und Live-RTT-Anzeige.**
