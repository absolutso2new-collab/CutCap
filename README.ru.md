<div align="center">

<img src="docs/icon.png" width="108" height="108" alt="CutCap">

# CutCap

**by w3ritt**

Бесплатный приватный видеоредактор с открытым исходным кодом — **локальный рендер, многодорожечный таймлайн, эффекты на Rust/WebGPU, ноль водяных знаков и ноль телеметрии**.

[English](README.md) · **Русский** · [简体中文](README.zh.md) · [Español](README.es.md)

[![License: MIT](https://img.shields.io/badge/лицензия-MIT-2ea44f?style=flat-square)](LICENSE)
[![Telemetry](https://img.shields.io/badge/телеметрия-0%25-111111?style=flat-square)](#возможности)
[![Stack](https://img.shields.io/badge/стек-Rust%20%2B%20WebGPU%20%2B%20Next.js-38bdf8?style=flat-square)](#быстрый-запуск)

<br>

<img src="docs/tour.gif" width="880" alt="CutCap preview">

</div>

---

## Возможности

- **100% локально и приватно:** видео не отправляется в облако — без аккаунтов, без водяных знаков, без подписок и с нулевой телеметрией.
- **Многодорожечный таймлайн:** видео, аудио, текст, стикеры, переходы, ключевые кадры, маски и мгновенное превью.
- **Ядро на Rust + WebGPU:** аппаратные шейдеры, эффекты, SDF-маски и WASM-композитор (`rust/crates/*`).
- **Запуск за минуту:** работает локально или через Docker Compose.

---

## Быстрый запуск

### Вариант 1: Docker Compose (рекомендуется)
```bash
git clone https://github.com/absolutso2new-collab/CutCap.git
cd CutCap
docker compose up -d
```
Открой `http://localhost:3000` в браузере.

### Вариант 2: Локальный запуск (Bun / Node)
```bash
git clone https://github.com/absolutso2new-collab/CutCap.git
cd CutCap
bun install
bun run dev
```

---

## Лицензия

MIT. Автор и разработчик — **w3ritt**.
