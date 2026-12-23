# cutcap-wasm

Shared video editor logic compiled to WebAssembly. Used by the [CutCap](https://github.com/cutcap/cutcap) web app.

## Install

```bash
npm install cutcap-wasm
```

## Usage

```ts
import { formatTimecode, mediaTimeFromSeconds } from "cutcap-wasm";

const ticks = mediaTimeFromSeconds(1.5);
const label = formatTimecode({ ticks });
```

All exports are documented in the [TypeScript definitions](./cutcap_wasm.d.ts).

## Source

Functions are implemented in Rust under [`rust/crates/`](../crates/). This package is the compiled WebAssembly output — do not edit it directly.

## Local development

The web app depends on the published `cutcap-wasm` package by default. If you are editing the WASM source in this repo and want `apps/web` to use your local build instead:

```bash
# From the repo root
bun run build:wasm

cd rust/wasm/pkg
bun link

cd ../../../apps/web
bun link cutcap-wasm
```

While you work, rebuild on changes from the repo root:

```bash
bun dev:wasm
```
