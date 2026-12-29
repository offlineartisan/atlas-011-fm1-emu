# atlas-011-fm1-emu

**Pocket bell** · Design bell tones with operator feedback.

![Atlas 011 Pocket bell CLAP editor with Ratio, Strike, Glass and Return controls](docs/screenshot.png)

[More in FM and chiptune](https://github.com/offlineartisan/gedk-atlas#fm-and-chiptune) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [joakimeriksson/fm1-emu](https://github.com/joakimeriksson/fm1-emu) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — M-VAVE FM-1 pocket FM synth emulator running community firmwares unchanged

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-011-fm1-emu/releases) page:

- **Linux (`x86_64`)**: `atlas-011-fm1-emu-linux-x86_64.clap.tar.gz` — extract `atlas-011-fm1-emu.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-011-fm1-emu-macos-arm64.clap.tar.gz` — extract `atlas-011-fm1-emu.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=11 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_011_fm1_emu.so` to `atlas-011-fm1-emu.clap`.
On macOS, package `target/release/libatlas_011_fm1_emu.dylib` into `atlas-011-fm1-emu.clap/Contents/MacOS/atlas-011-fm1-emu`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
