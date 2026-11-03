<p align="center">
  <img src="https://raw.githubusercontent.com/jarohull-ai/Audioticon/main/assets/logo.png" alt="Audioticon Logo" width="280" style="border-radius: 20px;" />
</p>

# 🎙️ Audioticon — The Emoji-Directed Audiobook Engine & Studio

> **Transform plain text and ebooks into broadcast-grade, multi-voiced audiobooks with intuitive emoji directing syntax and zero DAW complexity.**

[![Release](https://img.shields.io/github/v/release/jarohull-ai/Audioticon?color=blue&label=version)](https://github.com/jarohull-ai/Audioticon/releases)
[![CI Status](https://img.shields.io/github/actions/workflow/status/jarohull-ai/Audioticon/ci.yml?branch=main&label=CI)](https://github.com/jarohull-ai/Audioticon/actions)
[![License: MIT / Apache 2.0](https://img.shields.io/badge/license-MIT%20%2F%20Apache%202.0-green.svg)](https://github.com/jarohull-ai/Audioticon/blob/main/LICENSE)
[![Studio Demo](https://img.shields.io/badge/Studio-Live%203D%20Web-purple.svg)](https://jarohull-ai.github.io/Audioticon/)

---

## 🌟 Overview

**Audioticon** is an open-source, high-performance audiobook directing engine and visual workstation written in Rust. It eliminates the steep learning curve of traditional Digital Audio Workstations (DAWs) like Audacity, Reaper, or Pro Tools by replacing complex automation curves, clip slicing, and plugin chains with **declarative emoji directing markers embedded directly in your manuscript**.

Whether you are an indie author preparing an EPUB for Audible, a voice-over director casting multiple synthetic characters, or a developer automating audio publishing pipelines, Audioticon allows you to write, direct, rehearse, and master full-length audiobooks with real-time feedback.

```markdown
📖 Rozdział 1: Przebudzenie

🎙️ Poranek nad Warszawą był wyjątkowo chłodny. ⏸️ 
Adam podszedł do okna i odebrał wibrujący aparat. 📱

👩 Cześć Adam, czy masz już te dokumenty? 🛑

👨 💥 Jeszcze nie! — krzyknął, po czym zniżył ton. — 🤫 Szukam ich w archiwum... 😮‍💨
```

---

## 📑 Wiki Navigation

* **[Audioticon Complete Manual](Audioticon)**
* **[Emoji Directing Grammar](#-the-emoji-directing-grammar)**
* **[Broadcast Mastering Standards](#-audio-mastering--technical-specs)**
* **[CLI Commands & Workflows](#-command-line-interface-cli)**
* **[Studio & Web Interface](#-audioticon-studio-web-interface)**
* **[Configuration File (`audioticon.toml`)](#-configuration-audioticontoml)**
* **[Architecture & Engine Internals](#-project-architecture)**

---

## 🚀 Key Features

* **🎭 Emoji-Driven Directing**: Direct pacing, emotions, whispers, shouts, phone filters, and cathedral reverbs using intuitive inline emojis (`💥`, `🤫`, `📱`, `🏛️`, `⏸️`, `😮‍💨`, `🐢`, `🐇`).
* **👥 Multi-Voice Character Casting**: Seamlessly switch between narrator (`🎙️`), female characters (`👩`), and male characters (`👨`) or custom voice personas in real time without audio drift.
* **⚡ Blazing Fast Caching & Rehearsal**: Sentence-level SHA-256 chunking renders cached audio in **< 20 ms**, making iterative rehearsal and micro-edits instantaneous.
* **🎚️ Broadcast Mastering (EBU R128 & ACX)**: Automated normalization to **-19 LUFS (±1 LUFS)**, **True Peak <= -3.5 dBTP**, **44.1 kHz / 16-bit / 192 kbps**, ensuring 100% compliance with Audible (ACX), Apple Books, and Spotify.
* **📑 One-Click Book Import**: Ingest `.epub`, `.docx`, `.markdown`, and `.txt` files with intelligent structure detection, table-of-contents spine ordering, and deduplication.
* **🇵🇱 Advanced Polish Verbalizer**: Context-aware linguistic normalization for dates (*"24 lutego 2024 r."* → *"dwudziestego czwartego lutego dwa tysiące dwudziestego czwartego roku"*), hours (*"15:47"* → *"piętnasta czterdzieści siedem"*), inflected numbers (*"z 5 domów"* → *"z pięciu domów"*), decimals (*"2,5 zł"* → *"dwa i pół złotego"*), and Roman numerals.
* **🎛️ Revolver 3D Drum & Zen Studio**: An interactive, ergonomic web interface featuring a 3D Revolver drum, Bubble contextual menus, Notion-style slash commands (`/whisper`, `/pause`), and visual timeline blocks.
* **🔒 100% Offline & Private Option**: Powered by a high-throughput local Piper neural TTS ONNX runtime (Gosia, Darkman, Lessac) with fallback to Microsoft Edge Neural Cloud voices.

---

## 📖 The Emoji Directing Grammar

Audioticon uses an expressive syntax inspired by theatrical scripts. Every marker acts as a non-destructive instruction for the underlying synthesis and DSP pipelines.

### 1. Structural & Pauses
| Emoji | Token Name | Meaning & Engine Behavior |
|:---:|---|---|
| `📖` | **Chapter Marker** | Defines a new chapter boundary. Generates native ID3v2 / M4B chapter metadata with timestamps in the exported audiobook. |
| `🛑` | **Sentence Stop** | Inserts a clean sentence-ending pause (400 ms) and completes acoustic envelope decay. |
| `⏸️` | **Dramatic Pause** | Inserts an intentional dramatic silence (1,200 ms). Ideal for suspense or topic shifts. |
| `😮‍💨` | **Breath Pause** | Inserts a subtle natural narrator breath gap (600 ms). |

### 2. Cadence & Speed
| Emoji | Token Name | Multiplier | Usage Context |
|:---:|---|:---:|---|
| `🐢` | **Slow Tempo** | `0.80x` | Solemn declarations, contemplation, heavy narration, grief. |
| `🐇` | **Fast Tempo** | `1.25x` | Panic, hurried dialogue, action sequences, urgency. |

### 3. Dynamics & Loudness
| Emoji | Token Name | Gain Adjustment | Acoustic Filter |
|:---:|---|:---:|---|
| `💥` | **Shout / Exclamation** | `+6.0 dB` | Dynamic peak limiting, slight saturation. |
| `🤫` | **Whisper / Subdued** | `-6.0 dB` | High-frequency shelf smoothing, lowered dynamics. |
| `📈` | **Crescendo** | Linear ramp up | Progressive volume increase across the clause. |
| `📉` | **Decrescendo** | Linear ramp down | Progressive fading towards silence. |

### 4. Acoustic Environments & FX
| Emoji | Effect Name | DSP Chain Implementation |
|:---:|---|---|
| `📱` | **Telephone** | Bandpass filter (300 Hz – 3,400 Hz), subtle second-harmonic distortion. |
| `📻` | **Vintage Radio** | Narrow bandpass filter (500 Hz – 2,800 Hz) with gentle tape flutter and AM compression. |
| `🏛️` | **Cathedral / Hall** | Wet/Dry 35% convolution reverb with 2.8 s decay time. |
| `🏰` | **Dungeon / Vault** | Wet/Dry 45% dark chamber reverb with damped high frequencies. |
| `🤖` | **Cyborg / Robotic** | Ring modulation (50 Hz carrier) combined with robotic pitch flattening. |
| `💭` | **Inner Monologue** | Warm low-pass filter (2,200 Hz cutoff) with stereo widening. |

### 5. Multi-Voice Casting
| Emoji | Role | Piper Model (Local) | Edge TTS (Cloud) |
|:---:|---|---|---|
| `🎙️` | **Narrator (Default)** | `pl_PL-darkman-medium` / `en_US-lessac-medium` | `pl-PL-MarekNeural` / `en-US-GuyNeural` |
| `👩` | **Female Character** | `pl_PL-gosia-medium` | `pl-PL-ZofiaNeural` / `en-US-JennyNeural` |
| `👨` | **Male Character** | `pl_PL-mc_speech-medium` / `pl_PL-darkman-medium` | `pl-PL-MarekNeural` / `en-US-ChristopherNeural` |

---

## 🎛️ Audio Mastering & Technical Specs

Every file produced by Audioticon passes through a high-precision digital mastering chain built according to international broadcasting standards:

```
[TTS Neural Synthesizer] (22.05 / 24 kHz)
          │
          ▼
[Parametric Equalizer & Dynamic FX Processing]
          │
          ▼
[EBU R128 Loudness Normalizer (Target: -19.0 LUFS, LRA: 7 LU)]
          │
          ▼
[True-Peak Lookahead Brickwall Limiter (Ceiling: -3.5 dBTP)]
          │
          ▼
[High-Quality Polyphase Resampler (44.1 kHz, 16-bit Stereo / Mono)]
          │
          ▼
[Tagged Audio Container (MP3 @ 192 kbps or M4B with Chapter Table)]
```

### Certified Compliance Table
* **Integrated Loudness**: `-19.0 LUFS` (tolerance: ±1.0 LUFS)
* **True Peak Ceiling**: `-3.5 dBTP` (strictly prevents clipping and lossy encoder inter-sample distortion)
* **Loudness Range (LRA)**: `6.0 – 8.0 LU` (comfortably dynamic without ear fatigue)
* **Sampling Rate**: `44,100 Hz` (Audio CD standard)
* **Bitrate**: `192 kbps CBR` (MP3) or AAC LC (M4B)
* **Distributors**: Fully compliant with **Audible Creation Exchange (ACX)**, **Apple Books**, **Google Play Audiobooks**, and **Storytel**.

---

## 💻 Command Line Interface (CLI)

The `audioticon` binary provides a suite of developer-friendly commands for automated production.

### Installation
Download pre-built binaries from [Releases](https://github.com/jarohull-ai/Audioticon/releases), or compile from source using Rust:

```bash
git clone https://github.com/jarohull-ai/Audioticon.git
cd Audioticon
cargo build --release
sudo cp target/release/audioticon /usr/local/bin/
```

### Common Commands

#### 1. Render an Audiobook Script
```bash
# Render to mastered MP3 with ID3v2 chapters
audioticon render script.md -o audiobook.mp3

# Render directly to M4B audiobook container
audioticon render script.md -o audiobook.m4b --engine piper

# Fast draft render (skips mastering pass)
audioticon render script.md -o preview.mp3 --draft
```

#### 2. Convert Ebooks to Directable Scripts
```bash
# Extract EPUB into directed Markdown
audioticon script book.epub -o script.md

# Convert DOCX manuscript
audioticon script manuscript.docx -o script.md --verbalize
```

#### 3. Voice Model Management
```bash
# List available and installed offline models
audioticon models list

# Download recommended Polish & English voices
audioticon models download pl_PL-gosia-medium
audioticon models download pl_PL-darkman-medium
audioticon models download en_US-lessac-medium
```

#### 4. Launch the Visual Studio
```bash
# Start local studio server on port 3000
audioticon studio
# -> Opens http://localhost:3000 in your default browser
```

---

## 🎨 Audioticon Studio (Web Interface)

Audioticon includes a modern, zero-dependency web interface located in `docs/` and hosted live at [jarohull-ai.github.io/Audioticon/](https://jarohull-ai.github.io/Audioticon/).

### Features:
* **Revolver 3D Drum**: Cycle between scenes and chapters with smooth spatial perspective.
* **Bubble Context Menu**: Select any word or phrase to immediately wrap it in an emoji directive (`💥`, `🤫`, `📱`, `🏛️`).
* **Slash Commands**: Type `/` anywhere in the manuscript to trigger quick inserts (`/whisper`, `/pause`, `/phone`, `/cathedral`).
* **Audio Blocks Timeline**: Visually inspect sound markers, character changes, and estimated timing without reading raw tags.
* **Real-time Live Preview**: Listen to generated chunks in under 0.2 seconds powered by the local Piper worker pool.

---

## ⚙️ Configuration (`audioticon.toml`)

You can customize engine defaults, voice castings, and DSP filters by placing an `audioticon.toml` file in your project root:

```toml
[general]
default_engine = "piper"         # "piper" or "edge"
output_format = "mp3"            # "mp3", "m4b", or "wav"
sample_rate = 44100
cache_dir = ".audioticon_cache"

[mastering]
target_lufs = -19.0
true_peak_limit = -3.5
loudness_range = 7.0

[voices]
narrator = "pl_PL-darkman-medium"
female = "pl_PL-gosia-medium"
male = "pl_PL-darkman-medium"

[fx.phone]
low_cut = 300
high_cut = 3400
saturation = 0.15

[fx.reverb_cathedral]
wet = 0.35
room_size = 0.85
damping = 0.2
```

---

## 🏗️ Project Architecture

Audioticon is organized as a clean Rust workspace:

```
audioticon/
├── crates/
│   ├── core/           # Audio engine, DSP filters, Piper/Edge bindings, normalizer
│   │   ├── src/
│   │   │   ├── audio.rs       # Resampling, EBU R128 loudness, True-Peak limiter
│   │   │   ├── dsp.rs         # Telephone, radio, cathedral reverb, modulation
│   │   │   ├── importer.rs    # EPUB, DOCX, TXT, MD spine parser
│   │   │   ├── models.rs      # Piper ONNX model manager & SHA256 integrity
│   │   │   ├── normalizer.rs  # Polish verbalizer for dates, numbers, currencies
│   │   │   └── tts/           # Piper local worker pool & Edge websocket client
│   └── cli/            # Command-line interface, argument parsing, studio launcher
├── docs/               # Interactive 3D Web Studio (GitHub Pages)
├── tests/              # End-to-end regression & audio verification suites
└── Cargo.toml          # Workspace manifest
```

---

## 🤝 Contributing & License

Contributions are warmly welcomed! Please feel free to submit pull requests, propose new emoji sound directives, or report issues on GitHub.

* **Codebase License**: Dual-licensed under [MIT License](https://github.com/jarohull-ai/Audioticon/blob/main/LICENSE) and [Apache License 2.0](https://github.com/jarohull-ai/Audioticon/blob/main/LICENSE).
* **Voice Models**: Piper models are licensed under their respective creators' open licenses (CC-BY 4.0 / Open Data Commons).

---

*Authored with passion for literature and audio engineering by Jarosław Hull & The Audioticon Team.*
