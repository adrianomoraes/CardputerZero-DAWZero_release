# Changelog

All notable changes to **CardputerZero DAW Zero** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html):
- **MAJOR (`X.0.0`)**: Breaking session format or `DAWZERO_PLUGIN_API_VERSION` ABI changes.
- **MINOR (`0.X.0`)**: Backwards-compatible new features, UI tabs/workflows, or controller enhancements.
- **PATCH (`0.0.X`)**: Bug fixes, DSP/stability improvements, and documentation updates.

---

## [0.6.4] - 2026-12-05

### Added
- **2-Subtab `AUD` (`1:DEV | 2:ROUT`) — 6-Channel Audio Input Routing Matrix**:
  - Added **`AUD → 2:ROUT`** (`V` / `Q` / `E` or V61 Knob 4) showing all 6 audio channels (`AUD 1`–`AUD 6`) side-by-side with armed dot, **`MONO` / `ST`** channel mode badge, assigned sound card input (`IN 1 (L)`, `IN 2 (R)`, `IN 1+2 SUM`, `IN 1+2 ST`, `INST BUS`, `OFF`), and live **`MON`** status.
  - Mode-aware input cycling (`Z`/`C` or V61 Knob 3), instant **`MONO ↔ ST`** toggle (`ENTER` or V61 Button 4), and live input monitor toggle (`M`).
- **Per-Track `MONO / STEREO` Channel Mode (`TrackState::mono`)**:
  - Mono tracks sum L+R (`0.5 * (L + R)`) to center before Track FX & Pan during live monitoring, recording, playback, and offline `SES → 3:EXP` exports; Stereo tracks preserve independent L/R stereo imaging.
  - Added **`In12Sum` (`IN 1+2 SUM`)** mono-sum hardware input mode, synced **`Ch Mode`** row in **`MIX → 2:STRIP`**, **`A1m` / `A1s`** badges on **`MIX → 1:BOARD`**, and `t<i>_mono` persistence in `session.txt`.
- **`Empty (Reset)` vs `Keep Setup` New Session Selector (`SES → 1:PROJ`)**:
  - Row 5 (`New Session`) now lets you choose **`< Empty (Reset) >`** (resets tracks, FX, BPM, loops, automation, and stops hosted instruments) or **`< Keep Setup >`** (keeps current mixer/FX/instruments as a template).
- **`106Zero` Live Knob Passthrough & Bi-Directional Patch Sync**:
  - On **`MIX → 1:BOARD`**, when V61 **Button 1 is OFF** and a **`106Zero`** MIDI channel (`M1`/`M2`) is highlighted, **Knobs 1–4 (`CC 20..23`)** pass straight through to `106Zero` (and record into the MIDI clip when armed & recording).
  - Periodic `GET` sync on `DAWZERO_CTRL_SOCK` automatically updates DAW Zero's Patch & parameter fields when changed inside `106Zero`/`DXZero`/`PianoZero` and debounced auto-saves to `session.txt`.

---

## [0.6.3] - 2026-12-05

### Fixed
- **USB 1.1 Full-Duplex Capture Startup (`PCM2900C` / M-Track Duo on `dwc2`)**: `AudioEngine` now opens and starts stereo ALSA capture (`pcm_in`, 4-period buffer) **80 ms before** opening playback (`pcm_out`), preventing the Raspberry Pi `dwc2` USB controller from stalling stereo input capture.
- **Logarithmic dBFS VU Meters & Proper Ballistics**: Switched input, track, and master VU peak decay to a sample-rate-independent **180 ms** release (`exp(-frames / (0.18 * sr))`) and mapped all VU bars to a standard **-48 dBFS to 0 dBFS** logarithmic scale.

---

## [0.6.2] - 2026-12-01

### Added
- **Native `106Zero` Hosted Digital Instrument Support**:
  - Added **`106Zero`** (`106`) alongside `PianoZero` (`PNO`) and `DXZero` (`DXZ`) as a selectable hosted instrument on both **`MID 1`** and **`MID 2`** tracks (`MID → M1/M2`).
  - Full automatic PipeWire **`INST BUS`** stereo audio routing, strict per-track ALSA MIDI binding, real-time bi-directional hosted controls (`Bank`, `Patch`, `VCF Cutoff`, `VCF Reso`, `VCF Env Mod`, `Env Release`, `BBD Chorus`, `Shimmer Reverb`, `Arpeggiator`), audio bounce, and session save/restore.

---

## [0.6.1] - 2026-11-29

### Added
- **4-Subtab `REC` Workflow (`1:LIVE | 2:LOOP | 3:SET | 4:AUTO`)**:
  - **`1:LIVE` — Direct `Session BPM` Control**: Added a dedicated `Session BPM` row (`Z`/`C` ±1 BPM, `ENTER` +5 BPM, V61 Knob 3 smooth `40..240 BPM` sweep) right on `REC → 1:LIVE`.
  - **`3:SET` — Dedicated Loop Region Settings Subtab**: Separated loop region configuration (`Edit Loop A..J`, `Start Bar`, `Length`, `Repeats`, `Transition`, `Loop Enable`) into its own subtab synced to the loop highlighted on `2:LOOP`, with Row 0 (`Edit Loop`) allowing direct switching across `A..J` without leaving `3:SET`.
  - **`4:AUTO` — Secondary Vertical Scrollable Event List Editor (`EVT LIST`)**:
    - Press **V61 Button 4** (or **`L`** on keyboard) on `REC → 4:AUTO` to toggle between the **Bar-Rail Timeline** and the vertical scrollable **`EVT LIST`** editor.
    - Displays exact **`Bar.Beat.16th`** timestamps, color-coded category badges (`VOL`, `PAN`, `M/S`, `FX`, `LP`, `BPM`), human-readable values, and a right-edge scrollbar.
    - **Event Type Filter** (`Row 0: FLT` or **`T`** hotkey): filter by `ALL`, `VOL`, `PAN`, `M/S`, `FX`, or `LP/BPM`.
    - **Edit BOTH Value & Timestamp**: toggle **`VAL ↔ TIME`** with **`ENTER`** (or hands-free on V61: **Btn 1 ON + Knob 3 = Value**, **Btn 1 OFF + Knob 3 = 1/16th Timestamp**, **`U`/`I`** = ±1 beat), with automatic cursor tracking as moved events re-sort.
    - **Delete Individually (`D` / `DEL` / `BACKSPACE`)** with full **`Ctrl+Z` / `Ctrl+Y` Undo & Redo** for all manual automation edits (live auto-recorded events do not touch the Undo stack).
    - **Hybrid 4-Zone V61 Knob 2 Scroll**: Bottom 25% (`0..31`) accelerates UP, Middle 50% (`32..95`) selects 1-by-1 (`-3..0..+3`) with zero-jump handoff, Top 25% (`96..127`) accelerates DOWN.
    - **Double-Tap Play/Pause** rewinds to `Bar 1.1` and jumps the Event List cursor to the top.
- **Non-Destructive Pitch-Preserving WSOLA BPM Time-Stretch (Audio + MIDI + Automation)**:
  - Audio clips (`AudioClip::recorded_bpm`) and MIDI clips (`MidiClip::recorded_bpm`) persist their original recording tempo in `session.txt`.
  - Changing Session BPM automatically adapts MIDI timing and time-stretches all Audio clips in real time (and in `SES → 3:EXP` offline exports) using a zero-allocation **phase-aligned WSOLA (Waveform Similarity Overlap-Add)** engine (`±512`-sample search window, 0.00–0.39 cents pitch accuracy, bit-exact bypass at `1.0x`), while keeping all automation events bar-locked.

### Fixed
- **Automation Read BPM Snap-Back**: Manual BPM changes when `W:REC` is OFF now update the initial `INIT` (`frame == 0`) BPM snapshot (when no mid-song BPM automation exists) so loop wraps never snap BPM back.
- **Automation Scrubbing Rail Stability**: `set_bpm()` now always rescales `auto_events_` timestamps (including when chased during scrubbing), preventing bar-rail blocks from shifting across bars.
- **`4:AUTO` Playhead Shake & Stall**: Unified playhead `x` coordinates across `render_tab_rec()`, `render_tab_trk()`, and `update_live_telemetry()`, wrapped `song_frame_` inside `[0, arrangement_length_frames())` when Loop is ON, expanded linear `arrangement_total_bars()` dynamically when Loop is OFF, and synced the top-right `Bar.Beat` clock to the Final Timeline on `4:AUTO`.
- **Stable Event Ordering**: Replaced unstable `std::sort` on `auto_events_` with deterministic `std::stable_sort` (`frame → target → track → slot → param`) so `1.1.1` events never reshuffle during edits.
- **Deploy Build Stability**: Switched `deploy_cardputerzero.sh` remote compile to `scons -j1` to avoid RAM swapping on 414 MB CM0 devices.

---

## [0.6.0] - 2026-11-28

### Added
- **3-Subtab `REC` Workflow (`1:LIVE | 2:LOOP | 3:AUTO`)**:
  - **`2:LOOP` — 10-Loop Song Arrangement (`A`–`J`) with Mandatory Repeat Counts & Selectable Transitions**:
    - Expanded from 3 to **10 Loop Regions (`Loop A` through `Loop J`)**, each with configurable `Start Bar`, `Length`, and **`Repeats` (`OFF`, `x1..x16`)**, all persisted in `session.txt` (`loop_r0_r..loop_r9_r`).
    - Selectable **Transition Mode**: **`Next Bar`** (default), **`End of Loop`**, or **`Instant`** (with MIDI All-Notes-Off).
    - Deterministic auto-advancing arrangement: each enabled loop plays its exact repeat count (`1/2 → 2/2`), automatically advances to the next enabled loop (`A → B → C ... → J`), and wraps cleanly at the end of the full arrangement.
    - Free navigation: highlight any loop `A..J` + `ENTER` to jump/queue directly, or press global **`N`** from `TRK`, `MIX`, or `REC`.
  - **`3:AUTO` — Unfolded Final-Timeline Automation Engine & Visual Bar-Rail UI**:
    - Automation operates on the **unfolded Final Timeline (`song_frame_`) after loops** (so Loop A Rep 1 and Loop A Rep 2 have independent automation!).
    - Automatic **Initial-State Snapshot** captured when arming **`W:REC`** (or manually at any playhead position via **`SNAP`**), recording all 8 Track Volumes, Pans, Mutes, Solos, Master Volume, active Track & Master FX parameters/bypasses, and BPM so every playback starts in the exact right state.
    - **Visual Bar-Rail Timeline** (`U`/`I` zoomable): displays amber Loop Segment badges (`A1`, `A2`, `B1`, ...) along the top of the vertical bar rails, stacks color-coded neon automation rectangles (`VOL` teal, `PAN` cyan, `M/S` orange, `FX` magenta, `LP/BPM` amber) inside the exact bars where events occur, and tracks the live white playhead at 30 FPS with a live event readout.
    - Full **back-and-forth scrubbing (`Z`/`C` or V61 Knob 3)** on the Final Timeline with automatic loop/repeat sync, automation chasing, keyframe recording while stopped, and double-tap `SPACE` / V61 Button 2 rewind sync.
    - Persists automatically to `<session>/automation.txt` on session save/load, with per-lane filtering and clearing (`ALL`, `VOL`, `PAN`, `M/S`, `FX`, `LP`).
- **Marquee-Scrolling Help Overlays**:
  - Any Help overlay title, command, or description that exceeds its column width now smoothly scrolls as a circular marquee (`LV_LABEL_LONG_SCROLL_CIRCULAR`) so no text is ever clipped on `320×170`.

---

## [0.5.1] - 2026-11-28

### Added
- **6 New Built-In Stereo DSP FX Plugins (10 Total) & Clear-to-Empty (`MIX → 3:FX`)**:
  - Added **Plate Reverb** (`Size`, `Damp`, `Width`, `Mix`), **Stereo Chorus** (`Rate`, `Depth`, `Fdbk`, `Mix`), **4-Stage Phaser** (`Rate`, `Depth`, `Fdbk`, `Mix`), **Bus Compressor** (`Thresh`, `Ratio`, `Rel`, `Makeup`), **3-Band EQ** (`Low`, `Mid`, `High`), and **Lo-Fi Bitcrush** (`Bits`, `Down`, `Mix`) — all stereo, zero-allocation in RT audio, and supported in both live playback and `SES → 3:EXP` offline mixdowns.
  - Cycling the **FX Plugin** row on `MIX → 3:FX` now includes **`(Empty)`** at slot `0` so any effect can be cleanly unloaded with `Z`/`C` or Knob 3 (in addition to `DEL`).
- **Quick MIDI Render Overlay (`B` key) & Direct Master Bounce (`MID → 1:ROUT`)**:
  - Press **`B`** from any channel or subtrack view (`TRK`, `MIX`, `MID`) whenever `MID 1` or `MID 2` is selected to open a modal overlay to render the **entire MIDI channel (`All C1–C4`)** or a **single MIDI subtrack (`C1..C4`)** into any **Audio track (`AUD 1–6`) + subtrack (`Auto` or `C1..C4`)**, **`Master (FX)`** (`*_MasterFX.wav`), or **`Master (Dry)`** (`*_MasterDry.wav`).
  - Added **`None (OFF)`**, **`Master (FX)`**, and **`Master (Dry)`** to `Bounce To` on `MID → 1:ROUT` so hosted instruments can be unrouted from `AUD 1–6` or routed directly to Master with or without Master FX.
- **Centered Playhead + View Scrub Tool (`VIEW`) & Magnetic Object `SNAP` (`G` key)**:
  - Added **`VIEW`** as the first tool on `TRK → CLIP` (`0=VIEW, 1=SPLIT, 2=MOVE, 3=TRM-L, 4=TRM-R, 5=DUP, 6=JOIN, 7=DEL`) and toggleable via **`T`** on `TRK → WAVE`. Moving `Z`/`C` or V61 Knob 3 moves the playhead across the entire song while scrolling the zoomed viewport with it (head advances to center → viewport scrolls keeping head centered → head glides to end).
  - Added **`G`** (`SNAP` pill) on `TRK → TIME / WAVE / CLIP` to toggle magnetic object & grid snapping to other clips' start/end edges across all 8 tracks, the playhead, loop markers, and bar lines.
- **`MIX → 1:BOARD` Double-Click `S` / `M` & Relative Vertical Faders**:
  - **Double-click `S`** (≤ 450 ms) clears all Solos across all 8 channels (`All Solos: OFF`).
  - **Double-click `M`** (≤ 450 ms) unmutes all channels if any are muted (`All Mutes: OFF`), or mutes all channels if none are muted (`All Mutes: ON`, sending MIDI All-Notes-Off).
  - **V61 Knob 3** on `MIX → 1:BOARD` now controls vertical faders (`A1–M2`, `MST`) **relatively** with zero jump when switching channels, plus smooth **end-stop continuation** when the rotary knob hits `0` or `127` until pulled in the opposite direction.
- **Highlighted-Channel Live MIDI Keyboard Routing**:
  - Playing an external MIDI keyboard now routes live notes directly to the instrument connected to the **currently highlighted MIDI channel** (`M1` or `M2` on `MIX → 1:BOARD`, `TRK`, or `MID → 2:MID1 / 3:MID2`), with automatic Note-Off handoff when switching channels mid-note.

---

## [0.5.0] - 2026-11-27

### Added
- **Multi-Format Audio Export UI (`SES → 3:EXP`) & Upgraded Offline Mixdown Engine**:
  - Added dedicated **`3:EXP`** subtab under **`SES`** (`1:PROJ | 2:MON | 3:EXP`) with 11 configurable rows: **Format** (`WAV`, `FLAC`, `MP3`, `OGG`, `OPUS`), **Encoding** (`16/24/32-bit Float` WAV, `16/24-bit Lossless` FLAC, `128–320 kbps` MP3/OGG/OPUS), **Sample Rate** (`48 kHz` / `44.1 kHz`), **Channels** (`Stereo` / `Mono`), **Range** (`Full Song` or `Loop [start–end]`), **Loop Repeats** (`1x`–`8x`), **FX Tail** (`0s` / `2s` / `4s`), **Apply FX** (fresh offline Track + Master FX clones), **Normalize** (`OFF` / `-1.0 dB` / `-0.3 dB` two-pass zero-RAM peak scan), and **Export Mode** (`Mixdown Only` or `Mix + Stems`).
  - Native C++ RIFF/WAVE writer for native-rate WAV (`16/24/32f`) and zero-temp-file `f32le` piping into `ffmpeg` for compressed/resampled formats.
- **Dual Hosted Digital Instruments (`MID → 1:ROUT | 2:MID1 | 3:MID2`)**:
  - Each MIDI track (`MID 1` and `MID 2`) now hosts its own independent headless instrument (`PianoZero` or `DXZero`) with its own `DAWZERO_CTRL_SOCK` control socket, BPM sync, and strict ALSA Sequencer client ID binding (supporting **`PianoZero + DXZero`** or **`2× DXZero`**, with a RAM guardrail preventing `2× PianoZero` on 414 MB RAM).
  - Dedicated **`2:MID1`** and **`3:MID2`** subtabs put `Host Inst` launch/stop right on Row 0 followed directly by all live exported parameters (`Bank`, `Instrument`, `FX Wet Mix`, `Filter Cutoff`, etc.).
- **Dual Loop Strategies (Per-Session Selectable in `SES → 1:PROJ`)**:
  - **`Regions (A/B/C)` (Default)**: 3 switchable loop regions (`A`, `B`, `C`) with independent `[start–end]` markers (`Alt+U`/`Alt+I` on `TRK → TIME`) and quantized bar-boundary section switching via **`N`** (`LP A>B`).
  - **`Per-Track Poly`**: Independent per-track polyrhythmic loop lengths (`OFF, 1B, 2B, 3B, 4B, 6B, 8B`) on every Audio & MIDI track, wrapping organically during playback and `SES → 3:EXP` offline export.
- **Far-Right `MST` Master Volume Fader & Live 30 FPS VU Meters on `MIX → 1:BOARD`**:
  - Compacted channel strips to fit all **9 strips (`A1–A6`, `M1–M2`, `MST`)** with continuous live peak VU meters (`teal → amber → red`) and direct Master Volume + Master FX access.
- **Non-Destructive MIDI `Quantize` Slider on `MIX → 2:STRIP`**:
  - Per-MIDI-track real-time quantization slider (`OFF`, `1/32`, `1/16`, `1/8T`, `1/8`, `1/4`, `1/2`, saved in `session.txt` as `t<i>_mquant`), adjustable with `Z`/`C`, `ENTER`, or V61 Knob 3.
- **Zoom-Proportional Subtrack Tool Precision & Double-Tap Play/Stop Jump**:
  - `SPLIT`, `MOVE`, `TRM-L`, `TRM-R` (and `WAVE` scrubbing) step proportionally with horizontal zoom (`Z:ALL = 1 beat` down to `Z:4B = 1/16 beat`).
  - Double-tapping **`SPACE`** or **V61 Button 2** within `450 ms` stops and jumps the playhead to the start of the active subtrack / zoomed window (or Bar `1.1`).
- **Full Session State Persistence & `Demo_NeonPulse` Showcase Session**:
  - Sessions now persist and auto-restore Track & Master FX chains, per-subtrack Mute/Solo, Loop Mode & `A/B/C` / Poly loop lengths, MIDI Quantize, and running hosted instruments (`inst0_type`/`inst1_type`) with their saved patches (`inst0_init`/`inst1_init`), auto-saving on session switch and exit.
  - Added [`examples/Demo_NeonPulse/`](examples/Demo_NeonPulse/) and [`scripts/generate_demo_session.py`](scripts/generate_demo_session.py): an 8-bar, 120 BPM showcase session with all 6 Audio tracks, 2 MIDI tracks driving 2× `DXZero`, Track & Master FX, `A/B/C` regions, and polyrhythmic lengths.

### Changed
- **MIDI Channel Volume & Pan Control**: `MID 1` / `MID 2` mixer Volume & Pan now send MIDI **CC 7 / CC 10** and scale Note-On velocities independently per channel.
- **Wider `AUD` Device Labels**: Expanded `In Dev` / `Out Dev` text width to `31` characters so full USB/built-in device names display clearly.

### Fixed
- **Zero Hanging MIDI Notes on Mute / Solo**: Added `send_midi_all_notes_off()` (CC 64=0, CC 123=0, CC 120=0) on track Mute, Solo silencing, and subtrack Mute/Solo, and always pass pending Note-Off events through during playback.
- **Fixed UI Freeze When Switching `AUD` Input/Output Devices**: Made device/buffer switching non-blocking via async audio-thread restart and `snd_pcm_drop()` before `snd_pcm_close()`.
- **Fixed Double `shutdown()` Wiping Hosted Instruments on Exit**: Guarded `DawEngine::shutdown()` with `shutdown_done_` so `~DawEngine()` never overwrites `session.txt` after instruments stop, and initialized ALSA MIDI before session restore so hosted instruments bind immediately on reopen.

---

## [0.4.2] - 2026-11-27

### Added
- **3-Subtab `MIX` Console (`1:BOARD` | `2:STRIP` | `3:FX`)**:
  - Consolidated `FX` into `MIX` as subtab **`3:FX`**, streamlining the top ribbon to 6 tabs (`TRK | MIX | REC | MID | AUD | SES`).
  - Added **`MIX → 1:BOARD`** 8-channel vertical mixer console displaying all channels (`A1–A6`, `M1–M2`) side-by-side with top rotary Pan dials, vertical Volume sliders + live peak bars, and `M` / `S` / `FX` badges (`Z`/`C` or Knob 2 selects channel, `F`/`X` or Knob 3 adjusts volume, `U`/`I` adjusts pan, `M`/`S`/`A` toggles, `ENTER` opens `3:FX`).
- **`TRK → TIME` Loop Markers & Multi-Take Loop Recording (`C1→C4`)**:
  - Set Loop Start (`Alt+U` `[`) and Loop End (`Alt+I` `]`) markers on `TRK → TIME` and toggle loop playback/recording with **`L`**.
  - Recording with Loop enabled automatically rotates into the next empty subtrack (`C1→C4`) on every loop wrap, notifying `"No subtrack available (4/4 full)"` when all 4 slots are filled.
- **V61 Knob 4 Seamless Subtab + Tool Sweep on `TRK`**:
  - Turning Alesis V61 Knob 4 in `NAV` mode now sweeps continuously through `CTRL → TIME → WAVE → CLIP` and all 7 edit tools (`SPLIT / MOVE / TRM-L / TRM-R / DUP / JOIN / DEL`) while keeping `T` working as before.

### Changed
- **Selective `JOIN` Tool (`TRK → CLIP`)**:
  - `JOIN` now merges only **soloed** subtracks (if any subtrack on the track is soloed) or only **non-muted** subtracks (otherwise), leaving excluded subtracks untouched.
- **Clamped Linear Track Selection on `MIX`**:
  - Track selection on `MIX` (`1:BOARD`, `2:STRIP`, `3:FX`) now moves linearly from **`AUD 1` to `MID 2`** without wrapping around, for both keyboard (`Z`/`C`) and V61 **Knob 3**.

### Fixed
- **Loop Recording 4th Subtrack (`C4`) Handling**:
  - Fixed multi-take loop wrap checking to evaluate each armed track independently so a full 4/4 track (e.g. `MID 1`) no longer aborts recording on another armed track that still has `C4` open.

---

## [0.4.1] - 2026-11-26

### Added
- **Subtrack Clipboard (`Ctrl+C` / `Ctrl+V`) & Duplicate Tool (`DUP`)**:
  - Copy and paste Audio or MIDI subtracks (`C1–C4`) at the playhead across slots or same-type tracks with full 16-step `Ctrl+Z` / `Ctrl+Y` Undo & Redo.
  - Added **`DUP`** tool in `TRK → CLIP` to duplicate the selected subtrack directly into the next free slot right after it.

### Changed
- **`SPLIT` Promoted to First Tool in `TRK → CLIP`**:
  - Tool cycle order is now `SPLIT / MOVE / TRM-L / TRM-R / DUP / JOIN / DEL`.
- **Two-Column Yellow/White Help Overlay (`Alt+M` `?` / `Fn+H` / `H`)**:
  - Upgraded the context-sensitive Help overlay to an aligned 2-column layout with commands highlighted in yellow (`#FFE066`) and descriptions in white (`#F8FAFC`).

### Fixed
- **Edge-to-Edge Waveform Bin Scaling Under Zoom (`TRK → CLIP` & `TRK → WAVE`)**:
  - Replaced floored integer bin widths with proportional `(b * inner_w) / nbins` mapping (up to 80 bins in `CLIP`, 64 bins in `WAVE`), so inner amplitude waveforms always align pixel-exact with clip borders at every zoom level.

---

## [0.4.0] - 2026-11-25

### Added
- **Hosted Instrument Sequencer Auto-BPM Sync (`BPM|<bpm>`)**:
  - DAW Zero now pushes project BPM over `DAWZERO_CTRL_SOCK` on instrument launch (`READY`) and whenever BPM changes, allowing sequencer-equipped instruments like `DXZero` to auto-align to the DAW project tempo (`Sync DAW BPM`, ON by default).
- **Mini Waveform & MIDI Activity Previews + Per-Subtrack `M`/`S` in `TRK → CLIP`**:
  - Each `C1–C4` clip bar now displays centered mini waveform amplitude bars (Audio) or note ticks (MIDI) over a baseline so audio start/peaks are immediately visible when moving, trimming, or splitting.
  - Added per-subtrack Mute (`M`) and Solo (`S`) badges and real-time audio/MIDI playback support inside `TRK → CLIP`.
- **Vertical Amplitude Zoom (`Alt+U` / `Alt+I` = `[` / `]`) & Taller `WAVE` View**:
  - Added 5 vertical amplitude gain levels (`1x`, `2x`, `4x`, `8x`, `16x`) across `TRK → WAVE` (expanded to `86 px` tall) and `TRK → CLIP` mini waveforms.
- **Footer-Free Workspace & Context-Sensitive Help Overlay (`Alt+M` `?` / `Fn+H` / `H`)**:
  - Removed the static bottom tips bar across all views (reclaiming 17 px of vertical space; transient toasts and delete confirmations still appear briefly when needed).
  - Press and hold (> 250 ms) or tap **`Alt+M` (`?`)**, **`Fn+H` (`HELP`)**, or **`H`** to view context-sensitive commands for the active tab/subtab.
- **Global `K` Key Metronome Click Toggle**:
  - Press **`K`** on any tab to toggle the metronome click (`ON` / `OFF`) with toast confirmation.

### Fixed
- **Click-Free `INST BUS` Adaptive Micro-Resampling**:
  - Replaced hard ring-buffer drops with gentle 1–4 frame linear-interpolated clock-drift absorption and smooth underrun decay, eliminating cracks when playing sampled `DXZero` drums.
- **Multi-Track `Bounce To` (`AUD 1–6`) & `MID 1/2` Routing**:
  - Selecting `Bounce To` (`AUD 1–6`) or launching a hosted instrument now automatically routes `INST BUS`, arms/monitors the target audio track, disarms the previous `INST BUS` track, wires both `MID 1` and `MID 2`, and isolates `bounce_midi_trk_` during Live Bounce.

---

## [0.3.0] - 2026-11-25

### Added
- **Universal Hosted Instrument Control Protocol (`DAWZERO_CTRL_SOCK`) & `MID → 2:INST` Subtab**:
  - Any hosted CardputerZero digital instrument can now export `rotary`, `numeric`, `toggle`, and `trigger` controls over a lightweight Unix domain socket (`HELLO`, `DEF`, `VAL`, `SET`, `TRIG`, `GET`).
  - Split the **`MID`** tab into **`1:ROUT`** (routing & Live Bounce) and **`2:INST`** (dynamic instrument controls, switchable via `V`, `Q`/`E`, or V61 Knob 4, with smooth V61 Knob 3 sweeping).
  - **`DXZero` exported controls:** `Bank`, `Instrument` (Patch), `Seq Track`, `Seq Pattern`, `Seq Play/Stop`, `Seq Rewind`, `FX Wet Mix`, and `Filter Cutoff`.
  - **`PianoZero` exported controls:** `Sound Bank`, `Touch Curve`, `Reverb FX`, `Reverb Send`, `Tone Tilt EQ`, `Pedal/Mech` toggle, and `Pedal Level`.

---

## [0.2.0] - 2026-11-24

### Added
- **Hosted Headless Digital Instruments (`PianoZero` / `DXZero`) via Virtual `INST BUS`**:
  - Launch `PianoZero` or `DXZero` headlessly from **`MID → Host Inst`** with automatic PipeWire null-sink (`dawzero_inst_bus`) routing and ALSA Sequencer MIDI wiring.
  - Supports MIDI-only playback directly through `INST BUS` (checking both `MID 1` and `MID 2`), Audio-only live recording from the hosted instrument without requiring a MIDI track, and simultaneous MIDI + Audio Live Bounce.
- **4 Stacked Subtracks (`C1–C4`) for Both Audio & MIDI (`TRK → CLIP`)**:
  - Extended 4-slot stacked subtrack recording and editing to `MID 1–2` alongside `AUD 1–6`.
  - Added playhead-driven **`SPLIT`** (move playhead to exact cut point with Knob 3 or `Z`/`C`, press `ENTER` to slice), **`JOIN`** into `C1`, non-destructive **`MOVE` / `TRM-L` / `TRM-R`**, and fast double-tap **`D`** delete hotkey for tracks and subtracks.
- **16-Step Undo / Redo (`Ctrl+Z` / `Ctrl+Y` / `Ctrl+Shift+Z`)**:
  - Lightweight metadata-snapshot undo stack with 800 ms drag coalescing and zero PCM memory duplication.
- **Timeline Zoom (`U`/`I`) & Dual-Layer Alesis V61 Knobs**:
  - Added 5 zoom levels (`ALL`, `32B`, `16B`, `8B`, `4B`) with numbered bar ruler and bar/beat gridlines across `TIME`, `WAVE`, and `CLIP`.
  - Added dual-layer Alesis V61 rotary mode: **Btn 1 ON (`NAV`)** for Tab/Row/Value/Subtab navigation, **Btn 1 OFF (`ZOOM / MIX`)** for Zoom (`K1`), Window Pan (`K2`), Track Vol / FX P1 (`K3`), and Master Vol (`K4`).
- **Portable Session Persistence & Real-Time Health Monitor (`SES → 1:PROJ | 2:MON`)**:
  - Auto-save after every recording and on clean exit (`Hold ESC`), auto-restore on startup, relative filenames in `session.txt`, custom in-app session renaming, and live DSP CPU / `XRUN` / `INST BUS` underrun / RAM / CPU telemetry.
- **Zero-Series Neon Launcher Icon (`share/images/daw-zero.png`)**:
  - Replaced placeholder icon with a 100 × 100 RGBA Electric Blue & Neon Amber-Orange rounded neon icon matching `PianoZero` and `DXZero`, plus a 256 × 256 README header asset (`docs/daw-zero-icon.png`).

### Fixed
- **Crack-Free Real-Time Recording & `INST BUS` Capture**:
  - Replaced buffered `stdio` capture with unbuffered raw `read()` on `parec --latency-msec=5 --process-time-msec=5` feeding a 2-period jitter-buffered `StereoRingBuffer`, added dedicated `midi_mtx_` (removing `try_to_lock` silence drops), forced 48 kHz in hosted `PianoZero`, and installed `/etc/security/limits.d/99-audio-rt.conf` + `SCHED_FIFO` / `nice -11`.
- **Zero-Bleed Subtrack Overdubbing**:
  - Isolated live capture into dedicated `rec_l_` / `rec_r_` buffers so recording `C2–C4` never bleeds existing subtracks, while keeping track FX non-destructive on playback.
- **Full-Song MIDI Piano-Roll Rendering**:
  - Replaced the 120-note hard cutoff with even stride-sampling across all visible note-on events so recordings past Bar 5 draw completely.
- **Non-Blocking ALSA Duplex & Device Switching**:
  - Switched ALSA playback/capture to `SND_PCM_NONBLOCK` + 40 ms `snd_pcm_wait` and ensured `stop()` runs before `wpctl set-default`, preventing stalls or deadlocks when switching audio devices.

---

## [0.1.0] - 2026-11-23

### Added
- **Initial Release of CardputerZero DAW Zero**:
  - 8-track multitrack Audio (`AUD 1–6`) & MIDI (`MID 1–2`) engine at 48 kHz full-duplex (PipeWire + ALSA PCM + ALSA Sequencer).
  - Stable C ABI Modular DSP Plugin Host (`DAWZERO_PLUGIN_API_VERSION = 1`) with 4 built-in effects (`SVF Filter`, `Soft Overdrive`, `Stereo Delay`, `Gain & Utility`) and `dlopen` external `.so` plugin support (`plugins/example_lpf/example_lpf.cpp`).
  - 7-tab 320 × 170 LVGL 9.5 Neon UI (`TRK | MIX | FX | REC | MID | AUD | SES`) with dynamic framebuffer sizing for HDMI readiness.
  - CardputerZero `evdev` keyboard mapping (`F/X/Z/C`, `TAB`, `1–7`, `SPACE`, `R`, `A/M/S`, `L`, `Hold ESC`) and Alesis V61 USB-MIDI controller integration with LED sync (`CC 48–51`).
  - Ardour-compatible WAV + SMF Type 0 `.mid` + `mixdown.wav` session storage under `~/DAWZero-Sessions/`.
  - Automated native build & deploy script (`deploy_cardputerzero.sh`) reusing the CardputerZero LVGL 9.5 build cache.
