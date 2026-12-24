<div align="center">

# TTOS Studio — Automated Neural Narration & Full HD Presentation Video Generator

**Turn structured scripts and PowerPoint (`.pptx`) or PDF decks into synchronized, multi-speaker 1080p Full HD narrated videos in minutes — via an interactive web studio or automated CLI.**

🇬🇧 **English** | [🇪🇸 Español](./README.es.md)

[![Brochure EN](https://img.shields.io/badge/Brochure-English-0B5ED7?style=for-the-badge)](./docs/BROCHURE.en.md)
[![Folleto ES](https://img.shields.io/badge/Folleto-Espa%C3%B1ol-198754?style=for-the-badge)](./docs/FOLLETO.es.md)
[![Output](https://img.shields.io/badge/Output-1080p%20MP4%20%2B%20MP3-7C3AED?style=for-the-badge)](#high-level-architecture)
[![Showcase](https://img.shields.io/badge/Repo-Product%20Showcase-6366F1?style=for-the-badge)](#about-this-repository)

</div>

---

## About This Repository

This is a **public showcase repository** presenting the capabilities, high-level workflow, and product brochure of **TTOS Studio**. The synthesis pipeline, web backend, and source code remain private.

> Looking for a concise, shareable overview? Open the **[English Brochure (Markdown)](./docs/BROCHURE.en.md)** or the **[Printable One-Pager (HTML → PDF)](./docs/brochure-en.html)**.

---

## The Problem

Creating polished training videos, product explainers, or narrated slide presentations manually is slow and costly:

- **Recording & retakes:** A single typo or slide change forces re-recording voiceovers and re-editing timelines by hand.
- **Multi-speaker coordination:** Recording dialogues with multiple voices requires scheduling, studio alignment, and audio leveling.
- **Complex video editors:** Teams spend hours syncing slide transitions to audio tracks in heavy desktop editors.

## The Solution

**TTOS Studio** automates the entire slide-to-video pipeline from a plain-text script and a `.pptx` or `.pdf` deck:

1. **Interactive Web Studio (`TTOS Studio`):** Drag and drop your script and slide deck, automatically detect every speaker, assign neural voices with speed/pitch controls, preview audio live, and render with a built-in progress bar and video player.
2. **Batch CLI Automation:** Run unattended video or audio-only (MP3) generation straight from the command line for repeatable publishing workflows.

---

## Key Capabilities

| Area | Highlights |
| :--- | :--- |
| **Multi-Speaker Neural Voices** | Automatically detects all speakers in a script and lets you assign from 20+ natural neural voices with independent **speed** and **pitch** tuning. |
| **Live Voice Preview** | Test how each speaker sounds before rendering the full video, eliminating guesswork. |
| **Exact Slide Synchronization** | Converts `.pptx` and `.pdf` decks into crisp high-resolution slides and aligns each slide duration automatically to its spoken narration. |
| **Customizable Pacing** | Control pause durations between speakers on the same slide and transition pauses between slides (including zero-delay seamless transitions). |
| **Parallel Audio Synthesis** | Generates speech segments concurrently for fast turnaround even on long training decks. |
| **Full HD MP4 or Audio-Only MP3** | Exports ready-to-publish **1080p Full HD MP4** videos (with an embedded preview player) or consolidated **MP3** narration tracks. |

---

## High-Level Architecture

TTOS Studio orchestrates document rendering, parallel neural speech synthesis, and automated video composition in one streamlined pipeline:

```mermaid
flowchart LR
    Inputs["Inputs<br/>Slide Deck (.pptx / .pdf)<br/>+ Structured Script (.txt)"]
    Studio["TTOS Studio<br/>(Web UI or CLI)"]
    Slides["Slide Renderer<br/>(High-Res Frames)"]
    TTS["Neural Speech Engine<br/>(Multi-Speaker Voices)"]
    Composer["Media Composer<br/>(Audio/Video Sync)"]
    Output["Final Output<br/>1080p Full HD MP4<br/>or Consolidated MP3"]

    Inputs --> Studio
    Studio --> Slides
    Studio --> TTS
    Slides --> Composer
    TTS --> Composer
    Composer --> Output
```

### End-to-End Creation Flow

```mermaid
flowchart LR
    A["1. Upload Files<br/>Drag & drop deck + script"] --> B["2. Assign Voices<br/>Auto-detected speakers + live preview"]
    B --> C["3. Tune Pacing<br/>Slide & speaker pauses"]
    C --> D["4. Render & Download<br/>Live progress + built-in player"]
```

### Technology Overview (High Level)

- **Web Studio:** Modern browser-based studio with drag-and-drop uploads, live voice testing, real-time render progress, and embedded MP4 playback.
- **Synthesis & Rendering Pipeline:** Python automation combining neural text-to-speech synthesis, headless presentation rendering, and Full HD media composition.
- **Dual Mode:** Accessible both through the visual web UI for non-technical creators and through CLI parameters for automated pipelines.

---

## Visual Preview (Screenshots)

> *Note: Placeholder graphics are shown below until final screenshots are added to [`assets/screenshots/`](./assets/screenshots/). See the [screenshot checklist](./assets/screenshots/README.md).*

| File Upload (Script + Deck) | Multi-Speaker Voice Configuration |
| :---: | :---: |
| ![TTOS File Upload](assets/screenshots/01-studio-archivos.png) | ![TTOS Voice Config](assets/screenshots/02-configuracion-voces.png) |
| *Drag-and-drop `.txt` script and `.pptx` / `.pdf` presentation* | *Auto-detected speakers, neural voice selector, pitch/rate & preview* |

| Pacing & Live Render Progress | Built-In Full HD Player & Download |
| :---: | :---: |
| ![TTOS Render Progress](assets/screenshots/03-sincronizacion-render.png) | ![TTOS Final Video Player](assets/screenshots/04-video-reproductor.png) |
| *Slide/speaker timing controls and real-time render logs* | *Instant playback and MP4 download inside the studio* |

---

## Commercial Brochure & Materials

- **Markdown Brochure (GitHub-friendly):** [docs/BROCHURE.en.md](./docs/BROCHURE.en.md) | [docs/FOLLETO.es.md](./docs/FOLLETO.es.md)
- **Printable Brochure (HTML ready for PDF export):** [docs/brochure-en.html](./docs/brochure-en.html) | [docs/folleto-es.html](./docs/folleto-es.html)

---

## Contact & Inquiries

Interested in a live demo, custom video-automation pipelines, or institutional e-learning production tools?

- **Developer:** Orlando
- **WhatsApp:** [+54 381 472-0355](https://wa.me/543814720355)
- **Email:** [info@mastercode.net.ar](mailto:info@mastercode.net.ar)
- **GitHub:** [github.com/osposto](https://github.com/osposto)

---

<div align="center">
<sub>© 2026 Orlando — Public Showcase Repository. Full source code is proprietary and available for live review upon request.</sub>
</div>
