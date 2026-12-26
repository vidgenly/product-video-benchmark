# VidGenly Product Video Ad Benchmark

> **First-Party Disclosure**: This repository is published by the **VidGenly** team ([vidgenly.com](https://vidgenly.com/) — browser-only web studio; **no official Google Play or iOS app**). It is a **verifiable first-party benchmark**, *not* an independent third-party review.

Every case in this repository ships the **original copyright-free input image**, **exact prompt**, **raw unedited 720p MP4 output (`RAW_AI_OUTPUT`)**, **frame contact sheet**, **measured audio loudness (`dB`)**, and **honest known defects** — including a boundary failure case where cluttered backgrounds persist in 1-step image-to-video mode.

## Benchmark Summary (`benchmark-2026-12`)

| ID | Category | Preset | Render Time | Size | Audio (mean / max) | Text Fidelity | Verdict | Folder |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `VG-ROASTLAB-001` | Packaging | Packaging & Label Alive | `70s` | `3.6 MB` | `-60.9 / -45.3 dB` | `10/10` | **PASS** | [packaging-coffee](./benchmarks/packaging-coffee/) |
| `VG-AURASTUDIO-002` | Poster | Static Ad / Poster to Video | `55s` | `2.1 MB` | `-46.3 / -25.9 dB` | `10/10` | **PASS*** | [static-poster](./benchmarks/static-poster/) |
| `VG-MIDNIGHTPULSE-003` | Flyer | Event Flyer / Party Promo | `55s` | `2.8 MB` | `-18.0 / -6.9 dB` | `10/10` | **PASS** | [event-flyer](./benchmarks/event-flyer/) |
| `VG-SOLIS-004` | Perfume (boundary) | Luxury Splash (1-step I2V) | `40s` | `5.5 MB` | `-63.4 / -33.3 dB` | `10/10` | **CONDITIONAL** | [perfume-splash-boundary](./benchmarks/perfume-splash-boundary/) |

_*`VG-AURASTUDIO-002`: hollow gold ring emblem filled into a solid brushed-gold disc mid-clip; all typography stayed sharp._

## 6 Transparency Principles
1. **No cherry-picked edits**: Every video is tagged `RAW_AI_OUTPUT` (no cuts, upscaling, or audio dubbing).
2. **Boundary failures stay public**: `VG-SOLIS-004` is kept intentionally to show that 1-step I2V preserves cluttered desks/cables (requiring 2-step **Studio Cleanup**).
3. **Exact cost & attempt counts**: Every run records exact credits (`10 credits`, `720p Clean HD`) and attempt count (`1`).
4. **Measured audio loudness**: Native audio tracks are measured with `ffmpeg` (`mean`/`max dB`) rather than guessed.
5. **Reproducible inputs**: All input images are copyright-free test assets; zero private user photos are ever published.
6. **Clear entity identity**: Official web studio lives solely at [vidgenly.com](https://vidgenly.com/ai-product-video-ad).

## Call for Independent Testers (Open Invitation)

All 4 cases above are **first-party** tests by the VidGenly team. We are openly inviting non-VidGenly e-commerce sellers, indie designers, and AI video creators to run their own product photos and publish unfiltered feedback (positive, mixed, or negative).

- **Read the full rules, transparency guarantee & 7-question worksheet**: **[CALL_FOR_TESTERS.md](./CALL_FOR_TESTERS.md)**
- **Test credit grant**: `50–100` free VidGenly credits (clearly disclosed as non-cash test access) — **zero editorial control, zero pre-publication approval**.
- **Apply**: via [vidgenly.com/contact](https://vidgenly.com/contact) or by opening a [GitHub Issue](https://github.com/vidgenly/product-video-benchmark/issues).

## Repository Layout
- `CALL_FOR_TESTERS.md` — open invitation, editorial-independence rules, 7-question worksheet & independent tester log
- `benchmarks/` — 4 complete commercial test cases (`input.jpg`, `output.mp4`, `contact-sheet.jpg`, `prompt.txt`, `metadata.json`, `evaluation.md`)
- `comparisons/comparison-matrix.csv` — machine-readable summary table
- `methodology/` — testing method, scoring rubric, and known capability boundaries

## Try It Live
- **AI Product Video Ad Studio** (1-click presets + 2-step Studio Cleanup): https://vidgenly.com/ai-product-video-ad
- **Free AI Image to Video** (5 welcome credits, 7 days): https://vidgenly.com/image-to-video/free
- **Free Video Last Frame Extractor** (browser-local, zero upload): https://vidgenly.com/extract-last-frame-from-video
- **Free AI Video Prompt Generator**: https://vidgenly.com/ai-video-prompt-generator
- **Open Prompt Library**: https://github.com/vidgenly/awesome-image-to-video-prompts
