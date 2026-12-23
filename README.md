<div align="center">

<img src="docs/icon.png" width="108" height="108" alt="CutCap">

# CutCap

**by w3ritt**

Free, privacy-first open-source video editor — **local rendering, multi-track timeline, Rust/WebGPU effects, zero watermarks, zero telemetry**.

**English** · [Русский](README.ru.md) · [简体中文](README.zh.md) · [Español](README.es.md)

[![License: MIT](https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square)](LICENSE)
[![Telemetry](https://img.shields.io/badge/telemetry-zero-111111?style=flat-square)](#features)
[![Stack](https://img.shields.io/badge/core-Rust%20%2B%20WebGPU%20%2B%20Next.js-38bdf8?style=flat-square)](#quick-start)

<br>

<img src="docs/tour.gif" width="880" alt="CutCap preview">

</div>

---

## Features

- **100% private & local:** your videos never leave your device — no cloud uploads, no accounts, no watermarks, zero telemetry.
- **Multi-track timeline:** video, audio, text, stickers, transitions, keyframes, masks and real-time preview.
- **Rust + WebGPU core:** hardware-accelerated shaders, effects pipeline, SDF masks and WASM compositor (`rust/crates/*`).
- **Self-host or run locally:** launch in seconds with Docker Compose or `bun` / `npm`.

---

## Quick Start

### Option 1: Docker Compose (Recommended)
```bash
git clone https://github.com/absolutso2new-collab/CutCap.git
cd CutCap
docker compose up -d
```
Open `http://localhost:3000` in your browser.

### Option 2: Run Locally (Bun / Node)
```bash
git clone https://github.com/absolutso2new-collab/CutCap.git
cd CutCap
bun install
bun run dev
```

---

## License

MIT. Created and maintained by **w3ritt**.
