<div align="center">

<img src="assets/daw-zero-icon.png" width="180" height="180" alt="CardputerZero DAW Zero Icon" />

# CardputerZero DAW Zero

**Lightweight Multitrack Audio & MIDI Pocket DAW for M5Stack CardputerZero (`APPLaunch`)**

*Created by **Adriano Dias Moraes***

[![Latest Release](https://img.shields.io/badge/Release-v0.6.4-00E5B0?style=for-the-badge)](releases/v0.6.4/daw-zero_0.6.4-m5stack1_arm64.deb)
[![Platform](https://img.shields.io/badge/Platform-M5Stack%20CardputerZero%20(ARM64)-FF8C00?style=for-the-badge)](#installation)
[![Manual](https://img.shields.io/badge/User%20Manual-MANUAL.md-00D4FF?style=for-the-badge)](MANUAL.md)
[![Changelog](https://img.shields.io/badge/Changelog-CHANGELOG.md-FFB020?style=for-the-badge)](CHANGELOG.md)

</div>

---

## Overview

**CardputerZero DAW Zero** turns the pocket-sized **M5Stack CardputerZero** (`320×170` IPS display, 46-key matrix keyboard, ARM64 Linux) into a real-time **8-track Audio & MIDI Pocket DAW** (6 Audio + 2 MIDI tracks, 4 stacked subtracks `C1–C4` each) built on LVGL 9.5 Neon UI.

Record external instruments over USB audio interfaces (e.g., M-Audio M-Track Duo / `PCM2900C`) or the built-in `ES8389` codec, host [**PianoZero**](https://github.com/adrianomoraes/CardputerZero-PianoZero_release), [**DXZero**](https://github.com/adrianomoraes/CardputerZero-DXZero_release) and [**106Zero**](https://github.com/adrianomoraes/CardputerZero-106Zero_release) headlessly over a virtual PipeWire `INST BUS` with live parameter control inside `MID → 2:INST`, edit clips with 16-step `Ctrl+Z`/`Ctrl+Y` Undo & Redo, stack modular `.so` DSP effects, and export Ardour-compatible WAV/MIDI stems and stereo mixdowns.

<div align="center">

| `TRK → CTRL` — 8-Track Console | `TRK → TIME` — Timeline & Loop | `TRK → WAVE` — Waveform & Ruler |
|:---:|:---:|:---:|
| ![TRK CTRL](docs/images/tab-trk-ctrl.png) | ![TRK TIME](docs/images/tab-trk-time.png) | ![TRK WAVE](docs/images/tab-trk-wave.png) |
| **`TRK → CLIP` — 4 Subtracks (`C1–C4`)** | **`MIX → 1:BOARD` — 8-Ch + Master** | **`MIX → 2:STRIP` — Strip & Quantize** |
| ![TRK CLIP](docs/images/tab-trk-clip.png) | ![MIX BOARD](docs/images/tab-mix-board.png) | ![MIX STRIP](docs/images/tab-mix.png) |
| **`MIX → 3:FX` — Modular DSP Chain** | **`REC → 1:LIVE` — Input Monitor** | **`REC → 2:LOOP` — 10-Loop Arrangement** |
| ![MIX FX](docs/images/tab-fx.png) | ![REC LIVE](docs/images/tab-rec.png) | ![REC LOOP](docs/images/tab-rec-loop.png) |
| **`REC → 4:AUTO` — Automation & List** | **`MID → 1:ROUT` — Routing & Bounce** | **`MID → 2:MID1` — MID 1 Inst Controls** |
| ![REC AUTO](docs/images/tab-rec-auto.png) | ![MID ROUT](docs/images/tab-mid-rout.png) | ![MID 1](docs/images/tab-mid-inst.png) |
| **`MID → 3:MID2` — MID 2 Inst Controls** | **`AUD` — Audio Interface & Latency** | **`SES → 1:PROJ` — Sessions & Loop Mode** |
| ![MID 2](docs/images/tab-mid-inst2.png) | ![AUD Tab](docs/images/tab-aud.png) | ![SES PROJ](docs/images/tab-ses-proj.png) |
| **`SES → 2:MON` — Real-Time Monitor** | **`SES → 3:EXP` — Multi-Format Export** | **`HELP` — Marquee Context Overlay** |
| ![SES MON](docs/images/tab-ses-mon.png) | ![SES EXP](docs/images/tab-ses-exp.png) | ![HELP Overlay](docs/images/tab-help.png) |

</div>

---

## Releases & Downloads

| Version | Release Date | Package (ARM64 Debian) | Checksum | Notes |
|---|---|---|---|---|
| **`v0.6.4`** | 2026-12-05 | [`daw-zero_0.6.4-m5stack1_arm64.deb`](releases/v0.6.4/daw-zero_0.6.4-m5stack1_arm64.deb) | [`SHA256SUMS.txt`](releases/v0.6.4/SHA256SUMS.txt) | **2-subtab `AUD` (`1:DEV / 2:ROUT`) 6-Channel Input Routing Matrix**, **Per-Track `MONO / STEREO` Channel Mode (`In12Sum` + `MIX → 2:STRIP` `Ch Mode` + `A1m`/`A1s` badges)**, **`Empty (Reset)` vs `Keep Setup` New Session selector (`SES → 1:PROJ`)**, **`106Zero` V61 Knobs 1–4 passthrough on `MIX → 1:BOARD` + live bi-directional patch sync & session auto-save**, plus **v0.6.3 USB 1.1 capture-first duplex fix & logarithmic dBFS VU meters** — see [CHANGELOG.md](CHANGELOG.md) |
| **`v0.6.2`** | 2026-12-01 | [`daw-zero_0.6.2-m5stack1_arm64.deb`](releases/v0.6.2/daw-zero_0.6.2-m5stack1_arm64.deb) | [`SHA256SUMS.txt`](releases/v0.6.2/SHA256SUMS.txt) | **Native `106Zero` (`106`) Hosted Digital Instrument Support** alongside `PianoZero` (`PNO`) and `DXZero` (`DXZ`) on both `MID 1` and `MID 2`, with PipeWire `INST BUS` routing, real-time bi-directional controls, audio bounce, and session save/restore — see [CHANGELOG.md](CHANGELOG.md) |
| **`v0.6.1`** | 2026-11-29 | [`daw-zero_0.6.1-m5stack1_arm64.deb`](releases/v0.6.1/daw-zero_0.6.1-m5stack1_arm64.deb) | [`SHA256SUMS.txt`](releases/v0.6.1/SHA256SUMS.txt) | **4-subtab `REC` (`1:LIVE / 2:LOOP / 3:SET / 4:AUTO`)**, **Non-Destructive Pitch-Preserving WSOLA BPM Time-Stretch (Audio + MIDI + bar-locked Automation)**, **direct `Session BPM` row on `REC → 1:LIVE`**, **dedicated `3:SET` loop region settings subtab**, and **`4:AUTO` Secondary Vertical Scrollable `EVT LIST` Editor** (exact `Bar.Beat.16th` timestamps, Event Type Filter, Value & 1/16th Timestamp editing with cursor tracking, individual delete with `Ctrl+Z`/`Ctrl+Y` Undo/Redo, Hybrid 4-Zone V61 Knob 2 scroll, and double-tap Play/Pause rewind) — see [CHANGELOG.md](CHANGELOG.md) |
| **`v0.6.0`** | 2026-11-28 | [`daw-zero_0.6.0-m5stack1_arm64.deb`](releases/v0.6.0/daw-zero_0.6.0-m5stack1_arm64.deb) | [`SHA256SUMS.txt`](releases/v0.6.0/SHA256SUMS.txt) | **3-subtab `REC` (`1:LIVE / 2:LOOP / 3:AUTO`)**, **10-Loop Song Arrangement (`A–J`) with mandatory repeat counts (`OFF`, `x1..x16`) & selectable transitions (`Next Bar` / `End of Loop` / `Instant`)**, **Unfolded Final-Timeline Automation Engine (`automation.txt`) with automatic Initial-State Snapshot, Visual Bar-Rail UI, `A1/A2/B1` segment badges, back-and-forth scrubbing (`Z/C` & V61 Knob 3), and keyframe recording while stopped**, plus **Marquee-Scrolling Help Overlays** — see [CHANGELOG.md](CHANGELOG.md) |
| **`v0.5.1`** | 2026-11-28 | [`daw-zero_0.5.1-m5stack1_arm64.deb`](releases/v0.5.1/daw-zero_0.5.1-m5stack1_arm64.deb) | [`SHA256SUMS.txt`](releases/v0.5.1/SHA256SUMS.txt) | **6 new built-in stereo DSP FX (10 total: Reverb, Chorus, Phaser, Compressor, 3-Band EQ, Bitcrush) + `(Empty)` FX clear**, **`B` Quick MIDI Render Overlay** (All or single `C1–C4` → `AUD 1–6` subtrack or `Master FX / Master Dry`), **`None (OFF)` / `Master (FX)` / `Master (Dry)` Bounce targets**, **centered playhead + view scrub (`VIEW` tool)**, **`G` magnetic object/grid `SNAP` toggle**, **double-click `S`/`M` on `MIX → 1:BOARD`**, **relative V61 vertical faders with end-stop glide**, and **highlighted-channel live MIDI keyboard routing** — see [CHANGELOG.md](CHANGELOG.md) |
| **`v0.5.0`** | 2026-11-27 | [`daw-zero_0.5.0-m5stack1_arm64.deb`](releases/v0.5.0/daw-zero_0.5.0-m5stack1_arm64.deb) | [`SHA256SUMS.txt`](releases/v0.5.0/SHA256SUMS.txt) | **Multi-format Audio Export UI (`SES → 3:EXP`: WAV/FLAC/MP3/OGG/OPUS, Loop/Stems/FX/Norm)**, **Dual Hosted Digital Instruments (`MID → 2:MID1 | 3:MID2`) with auto-save/restore**, **Dual Loop Modes (`Regions A/B/C` + `Per-Track Poly`)**, **9-strip `MIX → 1:BOARD` with `MST` Master fader & 30 FPS VU meters**, **MIDI `Quantize` slider (`OFF..1/2`)**, **zoom-proportional tool precision**, **double-tap Play/Stop jump**, **MIDI All-Notes-Off on Mute/Solo**, and **non-blocking `AUD` device switching** — see [CHANGELOG.md](CHANGELOG.md) |
| **`v0.4.2`** | 2026-11-27 | [`daw-zero_0.4.2-m5stack1_arm64.deb`](releases/v0.4.2/daw-zero_0.4.2-m5stack1_arm64.deb) | [`SHA256SUMS.txt`](releases/v0.4.2/SHA256SUMS.txt) | **3-subtab `MIX` Console (`1:BOARD` vertical 8-ch mixer / `2:STRIP` / `3:FX`)**, **6-tab top ribbon**, **`TRK → TIME` loop markers (`Alt+U`/`Alt+I`, `L`) + multi-take loop recording (`C1→C4`)**, **V61 Knob 4 continuous subtab + tool sweep**, **selective `JOIN` (soloed / non-muted)**, and **clamped linear `MIX` track selection** — see [CHANGELOG.md](CHANGELOG.md) |
| **`v0.4.1`** | 2026-11-26 | [`daw-zero_0.4.1-m5stack1_arm64.deb`](releases/v0.4.1/daw-zero_0.4.1-m5stack1_arm64.deb) | [`SHA256SUMS.txt`](releases/v0.4.1/SHA256SUMS.txt) | **Subtrack `Ctrl+C`/`Ctrl+V` copy/paste**, **`DUP` duplicate tool**, **`SPLIT` as first tool**, **2-column yellow/white Help overlay**, and **pixel-exact proportional waveform scaling under zoom** — see [CHANGELOG.md](CHANGELOG.md) |
| **`v0.4.0`** | 2026-11-25 | [`daw-zero_0.4.0-m5stack1_arm64.deb`](releases/v0.4.0/daw-zero_0.4.0-m5stack1_arm64.deb) | [`SHA256SUMS.txt`](releases/v0.4.0/SHA256SUMS.txt) | **Sequencer BPM Auto-Sync** (`BPM\|<val>`), **mini waveform & MIDI previews + per-subtrack `M`/`S`** in `TRK → CLIP`, **vertical amplitude zoom** (`Alt+U/I`, `1x–16x`) + taller `WAVE`, **footer-free UI + Help overlay** (`Alt+M` `?` / `Fn+H` / `H`), **global `K` Click toggle**, **click-free adaptive `INST BUS` resampler**, and **multi-track `Bounce To` auto-routing** — see [CHANGELOG.md](CHANGELOG.md) |
| **`v0.3.0`** | 2026-11-25 | [`daw-zero_0.3.0-m5stack1_arm64.deb`](releases/v0.3.0/daw-zero_0.3.0-m5stack1_arm64.deb) | [`SHA256SUMS.txt`](releases/v0.3.0/SHA256SUMS.txt) | Initial public `.deb` release — 8 tracks × 4 stacked subtracks (`C1–C4`), 16-step Undo/Redo, timeline zoom (`U`/`I` & dual-layer Alesis V61 knobs), hosted `PianoZero`/`DXZero` via `INST BUS` + universal `DAWZERO_CTRL_SOCK` (`MID → 2:INST`), modular `.so` DSP FX host (`example_lpf.so` included), and neon launcher icon — see [CHANGELOG.md](CHANGELOG.md) |

---

## Installation

No compiler or build tools required. Install the prebuilt ARM64 `.deb` package directly on your M5Stack CardputerZero:

### Option 1: Install Directly on CardputerZero
Download the `.deb` package to your CardputerZero and run:
```bash
sudo apt install -y ./daw-zero_0.6.4-m5stack1_arm64.deb
```

### Option 2: Install Remotely Over SSH (from macOS / Linux / Windows)
```bash
scp releases/v0.6.4/daw-zero_0.6.4-m5stack1_arm64.deb <user>@<cardputer-ip>:/tmp/
ssh <user>@<cardputer-ip> "sudo apt install -y /tmp/daw-zero_0.6.4-m5stack1_arm64.deb"
```

After installation, **DAW Zero** appears automatically in the CardputerZero **`APPLaunch`** launcher with its neon icon.

### Verify Package Integrity (Optional)
```bash
cd releases/v0.6.4
sha256sum -c SHA256SUMS.txt
```

### Uninstall
```bash
sudo apt remove daw-zero
```
*(Your saved sessions in `~/DAWZero-Sessions/` and custom `.so` plugins in `~/.config/daw-zero/plugins/` are preserved.)*

---

## Documentation
- **[MANUAL.md](MANUAL.md)** — Complete operating guide, keyboard & dual-layer Alesis V61 reference, subtrack editing, hosted instruments & Live Bounce workflows, and custom `.so` DSP plugin authoring guide.
- **[CHANGELOG.md](CHANGELOG.md)** — Full version history and release notes.

## License
MIT — Adriano Dias Moraes
