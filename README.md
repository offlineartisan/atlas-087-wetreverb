# atlas-087-wetreverb

**Quantized hall** · Choose between five vintage digital spaces.

![Atlas 087 Quantized hall CLAP editor with Program, Size, Damping and Blend controls](docs/screenshot.png)

[More in Reverb and space](https://github.com/offlineartisan/gedk-atlas#reverb-and-space) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [yonie/WetReverb](https://github.com/yonie/WetReverb) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — 80s 5-mode 24 kHz / 12-bit rack digital reverb

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-087-wetreverb/releases) page:

- **Linux (`x86_64`)**: `atlas-087-wetreverb-linux-x86_64.clap.tar.gz` — extract `atlas-087-wetreverb.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-087-wetreverb-macos-arm64.clap.tar.gz` — extract `atlas-087-wetreverb.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=87 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_087_wetreverb.so` to `atlas-087-wetreverb.clap`.
On macOS, package `target/release/libatlas_087_wetreverb.dylib` into `atlas-087-wetreverb.clap/Contents/MacOS/atlas-087-wetreverb`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
