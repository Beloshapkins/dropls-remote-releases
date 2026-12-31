<div align="center">

<img src="../assets/DroplsRemoteBadge.png" width="96" height="96" alt="Dropls Remote" />

# Dropls Remote

**macOS, Windows, Linux용 빠르고 안전한 로컬 네트워크 원격 화면 및 제어**
클라우드 없음 · 계정 없음 · TLS 1.3 + SHA‑256

[![Website](https://img.shields.io/badge/Website-dropls.app-6486ff?style=flat-square)](https://dropls.app/en/remote/)
[![Latest Release](https://img.shields.io/badge/Release-v0.3.4-4fca8c?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)
[![Powered by Rust](https://img.shields.io/badge/Desktop_Core-Rust_%2B_egui-f74c00?style=flat-square)](https://github.com/Beloshapkins/dropls-remote-releases/releases/tag/v0.3.4)

[English](../README.md) · [Русский](README.ru.md) · [Беларуская](README.be.md) · [Українська](README.uk.md) · [Deutsch](README.de-DE.md) · [Español](README.es-419.md) · [Português](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · **한국어** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

</div>

---

### 최신 릴리스 — `v0.3.4`

모든 데스크톱 버전(**macOS, Windows, Linux**)은 통합 네이티브 **Rust 코어 + egui**로 동작합니다 (즉시 실행, 낮은 지연 시간, Electron / WebView 없음).

| 플랫폼 | 버전 | 다운로드 |
|---|---|---|
| **macOS** (Apple Silicon, macOS 13+) | `0.3.4` | [DroplsRemote-macOS-0.3.4-arm64.dmg](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-macOS-0.3.4-arm64.dmg) (`6.4 MB`) |
| **Windows** (Windows 10/11 x64) | `0.3.4` | [DroplsRemote-Windows-0.3.4-x64-Setup.exe](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Setup.exe) (`4.1 MB`) · [포터블 `.exe`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64.exe) (`12 MB`)  · [Store `.appx`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Windows-0.3.4-x64-Store.appx) (`5.4 MB`) |
| **Linux** (Ubuntu / Debian x64) | `0.3.4` | [DroplsRemote-Linux-0.3.4-amd64.deb](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.deb) (`7.6 MB`) · [포터블 `.tar.gz`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-x64.tar.gz) (`10 MB`)  · [Snap `.snap`](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/DroplsRemote-Linux-0.3.4-amd64.snap) (`11 MB`) |
| **체크섬** | — | [SHA256SUMS.txt](https://github.com/Beloshapkins/dropls-remote-releases/releases/download/v0.3.4/SHA256SUMS.txt) |

#### `v0.3.4`의 새로운 기능
- **네이티브 Rust 재작성:** macOS, Windows, Linux 빌드가 단일 Rust 워크스페이스(`dropls-remote-core` + `egui`)로 통합되었으며 Electron이 완전히 제거되었습니다.
- **Linux 버전 추가:** `.deb` 패키지, 포터블 `.tar.gz` (`install.sh` / `uninstall.sh`), Wayland 클립보드 지원.
- **새 Dropls Remote 로고:** macOS(`.icns`), Windows(`.ico`), Linux(`.png`)에 `Remote` 배지가 적용되었습니다.
- **11개 언어 완전 현지화:** 벨라루스어(`be`), 독일어(`de-DE`), 영어(`en`), 스페인어(`es-419`), 인도네시아어(`id`), 한국어(`ko-KR`), 포르투갈어(`pt-BR`), 러시아어(`ru`), 우크라이나어(`uk`), 중국어 간체(`zh-CN`), 중국어 번체(`zh-TW`).
- **Dropls 스타일 상단 아이콘:** [Dropls](https://github.com/Beloshapkins/dropls-releases)와 동일한 눈, 언어 배지(`KO` / `EN` / `CN` / `TW`…), 톱니바퀴 버튼. 홈 화면에서는 시스템 언어와 영어를 전환하고, 설정에서 11개 언어를 모두 선택할 수 있습니다.
- **원클릭 “Dropls로 붙여넣기”:** 세션 중 파일을 복사하면 상단 도구 모음에 버튼이 나타나 실행 중인 Dropls로 대상 컴퓨터에 즉시 전송할 수 있습니다.
- **다중 모니터 버블, 공유 텍스트 클립보드, Windows 및 Linux용 `Cmd -> Ctrl`, 실시간 RTT 표시.**
