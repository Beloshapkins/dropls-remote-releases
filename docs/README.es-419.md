<div align="center">

<img src="../assets/DroplsRemoteBadge.png" width="96" height="96" alt="Dropls Remote" />

# Dropls Remote

**Escritorio remoto y control de pantalla rápido y privado en red local para macOS, Windows y Linux**
Sin nube · Sin cuentas · TLS 1.3 + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app/en/remote/)
[![Latest Release](https://img.shields.io/badge/Release-v0.3.4-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_egui-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · [Українська](README.uk.md) · [Deutsch](README.de-DE.md) · **Español** · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · [한국어](README.ko-KR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

</div>

---

### Última versión — `v0.3.4`

Todas las versiones de escritorio (**macOS, Windows y Linux**) funcionan con el núcleo nativo unificado **Rust + egui** (inicio instantáneo, baja latencia, sin Electron ni WebView).

| Plataforma | Versión | Descargar |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.3.4` | [DroplsRemote-macOS-0.3.4-arm64.dmg](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-macOS-0.3.4-arm64.dmg) (`6.4 MB`) |
| **Windows** (Windows 10/11 x64) | `0.3.4` | [DroplsRemote-Windows-0.3.4-x64-Setup.exe](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Setup.exe) (`4.1 MB`) · [Portátil `.exe`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64.exe) (`12 MB`)  · [Store `.appx`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Store.appx) (`5.4 MB`) |
| **Linux** (Ubuntu / Debian x64) | `0.3.4` | [DroplsRemote-Linux-0.3.4-amd64.deb](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.deb) (`7.6 MB`) · [Portátil `.tar.gz`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-x64.tar.gz) (`10 MB`)  · [Snap `.snap`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.snap) (`11 MB`) |
| **Sumas de verificación** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/SHA256SUMS.txt) |

#### Novedades en `v0.3.4`
- **Versión nativa en Rust:** las compilaciones para macOS, Windows y Linux se generan desde un único proyecto Rust (`dropls-remote-core` + `egui`); Electron fue eliminado por completo.
- **Versión para Linux:** paquete `.deb`, archivo portátil `.tar.gz` (`install.sh` / `uninstall.sh`) y soporte para portapapeles de Wayland.
- **Nuevo logotipo de Dropls Remote** con insignia `Remote` azul oscuro para macOS (`.icns`), Windows (`.ico`) y Linux (`.png`).
- **Localización completa a 11 idiomas:** bielorruso (`be`), alemán (`de-DE`), inglés (`en`), español (`es-419`), indonesio (`id`), coreano (`ko-KR`), portugués (`pt-BR`), ruso (`ru`), ucraniano (`uk`), chino simplificado (`zh-CN`) y chino tradicional (`zh-TW`).
- **Botones superiores al estilo de Dropls:** íconos minimalistas de ojo, código de idioma (`ES` / `EN` / `CN` / `TW`…) y engranaje como en [Dropls](https://github.com/Beloshapkins/dropls-releases). La pantalla principal alterna entre el idioma del sistema e inglés; los 11 idiomas están en Configuración.
- **Botón «Pegar vía Dropls»:** al copiar archivos durante una sesión activa, aparece en la barra superior para enviarlos directamente a la computadora remota mediante Dropls.
- **Burbujas de monitores, portapapeles compartido, `Cmd -> Ctrl` para Windows y Linux, e indicador RTT.**
