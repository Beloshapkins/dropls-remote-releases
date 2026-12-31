<div align="center">

<img src="../assets/DroplsRemoteBadge.png" width="96" height="96" alt="Dropls Remote" />

# Dropls Remote

**Acesso remoto e controle de tela rápido e privado na rede local para macOS, Windows e Linux**
Sem nuvem · Sem contas · TLS 1.3 + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app/en/remote/)
[![Latest Release](https://img.shields.io/badge/Release-v0.3.4-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_egui-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · [Українська](README.uk.md) · [Deutsch](README.de-DE.md) · [Español](README.es-419.md) · **Português** · [Bahasa Indonesia](README.id.md) · [한국어](README.ko-KR.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

</div>

---

### Versão mais recente — `v0.3.4`

Todas as versões para desktop (**macOS, Windows e Linux**) usam o núcleo nativo unificado **Rust + egui** (inicialização instantânea, baixa latência, sem Electron nem WebView).

| Plataforma | Versão | Download |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.3.4` | [DroplsRemote-macOS-0.3.4-arm64.dmg](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-macOS-0.3.4-arm64.dmg) (`6.4 MB`) |
| **Windows** (Windows 10/11 x64) | `0.3.4` | [DroplsRemote-Windows-0.3.4-x64-Setup.exe](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Setup.exe) (`4.1 MB`) · [Portátil `.exe`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64.exe) (`12 MB`)  · [Store `.appx`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Store.appx) (`5.4 MB`) |
| **Linux** (Ubuntu / Debian x64) | `0.3.4` | [DroplsRemote-Linux-0.3.4-amd64.deb](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.deb) (`7.6 MB`) · [Portátil `.tar.gz`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-x64.tar.gz) (`10 MB`)  · [Snap `.snap`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.snap) (`11 MB`) |
| **Checksums** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/SHA256SUMS.txt) |

#### Novidades na `v0.3.4`
- **Reescrita nativa em Rust:** macOS, Windows e Linux agora são compilados a partir de um único workspace Rust (`dropls-remote-core` + `egui`); o Electron foi totalmente removido.
- **Versão para Linux adicionada:** pacote `.deb`, arquivo portátil `.tar.gz` (`install.sh` / `uninstall.sh`) e suporte à área de transferência do Wayland.
- **Novo logotipo Dropls Remote** com selo `Remote` azul escuro para macOS (`.icns`), Windows (`.ico`) e Linux (`.png`).
- **Localização completa em 11 idiomas:** bielorrusso (`be`), alemão (`de-DE`), inglês (`en`), espanhol (`es-419`), indonésio (`id`), coreano (`ko-KR`), português (`pt-BR`), russo (`ru`), ucraniano (`uk`), chinês simplificado (`zh-CN`) e chinês tradicional (`zh-TW`).
- **Botões no estilo do Dropls:** ícones minimalistas de olho, código de idioma (`PT` / `EN` / `CN` / `TW`…) e engrenagem como no [Dropls](https://github.com/Beloshapkins/dropls-releases). A tela inicial alterna entre o idioma do sistema e inglês; todos os 11 estão nas Configurações.
- **Botão “Colar pelo Dropls”:** ao copiar arquivos durante uma sessão, o botão aparece na barra superior para enviá-los diretamente ao computador aberto via Dropls.
- **Bolhas de monitores, área de transferência compartilhada, `Cmd -> Ctrl` para Windows e Linux, e indicador de latência RTT.**
