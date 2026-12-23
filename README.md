# Mika PC — Private Local-First AI Companion for Windows

> **Project Showcase (Private Source)** — This repository hosts the public demo, architecture summary, and screenshots for **Mika PC**. Application source code is private; this project is not open source.

**Mika PC** is a standalone, local-first AI desktop companion that runs chat, on-device vision/OCR, persistent SQLite FTS5 memory, and 60fps pre-rendered avatar playback on a single consumer GPU (NVIDIA RTX 4090) — with zero required cloud calls.

- **Interactive Project Page:** [elibarnes77-web.github.io/mika-showcase](https://elibarnes77-web.github.io/mika-showcase/)
- **Recorded Live Demo:** [`demo.mp4`](./demo.mp4) *(1920×1080, 60fps H.264, 73s, 17.6 MB, silent with captions)*

---

## Where Grok Fits

Mika PC is built local-first for privacy and zero per-token overhead on everyday desktop tasks. Today, the codebase includes an **optional bring-your-own-key (BYOK) Grok API hook** for users who want cloud fallback. On the roadmap: selective hybrid routing that escalates heavy multi-step reasoning, deep research, and coding workflows to Grok while keeping personal memory, screen context, and daily chat private on local hardware.

---

## Verified Live Features

Everything below was tested on Windows 11 with an NVIDIA RTX 4090 (24 GB VRAM), using an isolated demo profile. The demo video shows everything except the smaller Qwen 2.5 chat models, which were tested separately. Waits are sped up where labeled.

- **Local-First LLM Chat:** FastAPI backend talking directly to local Ollama models (`qwen3.8:27b` live in the demo; `qwen2.5:14b` and `qwen2.5:7b` also tested locally) with zero required cloud API calls.
- **On-Device Image Vision & OCR:** Upload or drop images into `/api/vision/identify` for local metadata extraction, Windows WinRT OCR text recognition, and local `qwen2.5vl:7b` vision summaries (tested CPU-only with the chat model unloaded).
- **Persistent SQLite + FTS5 Memory:** Add, view, and recall structured local facts in SQLite FTS5; newly added memories are immediately grounded into subsequent chat replies.
- **Pre-Rendered 60fps Avatar Playback:** Smooth looping pre-rendered 60fps motion clips (shown with the holographic **Solis** avatar) synchronized with chat and thinking/speaking UI states.

---

## Screenshots

| Local-First Chat (`qwen3.8:27b`) | On-Device Vision & WinRT OCR (`qwen2.5vl:7b`) |
| :---: | :---: |
| ![Local-First Chat](./01-local-chat.png) | ![On-Device Vision & OCR](./02-screen-vision.png) |

| Persistent Local Memory (SQLite + FTS5) | Live Memory Recall in Chat |
| :---: | :---: |
| ![Persistent Local Memory](./03-local-memory.png) | ![Live Memory Recall](./04-memory-recall.png) |

---

## Coming Next

Both features are in the works and not available to download yet.

- **PC-to-phone connection:** Link the Mika Android app to Mika on your PC. The phone uses the PC's larger local model when it can reach it, and falls back to a smaller model on the phone when it can't.
- **Downloadable avatar packs:** New looks to download and add to Mika. The preview art shows 20 planned characters, including four animal companions.

![Preview art for upcoming Mika avatar packs](./avatar-packs-preview.jpg)

---

## Architecture

```mermaid
flowchart LR
    UI["Desktop Web UI<br/>Chat · Identify Dropzone · Memory Modal · 60fps Solis Clips"] --> API["Mika PC Core (Python / FastAPI)"]
    API --> Ollama["Local Ollama<br/>qwen3.8:27b · qwen2.5vl:7b"]
    API --> OCR["Windows WinRT OCR"]
    API --> DB[("Local SQLite + FTS5")]
    API -. "Optional BYOK Hook (Roadmap: Hybrid Routing)" .-> Grok["Grok API"]
```

---

## How It Is Built

Mika PC is designed and directed by **Eli Barnes** ([elibarnes77.com](https://elibarnes77.com)), who architects features, reviews live builds, and ships iteratively by directing AI coding agents end-to-end.

---

## Honest Status

- **Working & verified live today (Windows desktop):** Local Ollama chat (`qwen3.8:27b`, `qwen2.5:14b`, `qwen2.5:7b`), on-device WinRT OCR + `qwen2.5vl:7b` image analysis, SQLite FTS5 memory CRUD and live chat recall, and pre-rendered 60fps Solis avatar clip playback.
- **In development / roadmap:**
  - **Mika Android app and PC-to-phone connection:** In development; not yet released.
  - **Downloadable avatar packs:** In development; not yet released.
  - **Grok cloud integration:** Optional BYOK API hook exists in code today; automated hybrid local-to-Grok escalation is planned on the roadmap.
  - **Real-time avatar synthesis:** Current desktop avatar playback uses pre-rendered 60fps video clips rather than real-time 3D/neural rendering.
- **Source availability:** Private repository (not open source). No public user base or revenue claims.
