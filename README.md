# VidGenly Product Video Ad Benchmark

> **First-Party Disclosure**: This repository is published by the **VidGenly** team ([vidgenly.com](https://vidgenly.com/) — browser-only web studio; **no official Google Play or iOS app**). It is a **verifiable first-party benchmark**, *not* an independent third-party review.

Every case in this repository ships the **original copyright-free input image**, **exact prompt**, **raw unedited 720p MP4 output (`RAW_AI_OUTPUT`)**, **frame contact sheet**, **measured audio loudness (`dB`)**, and **honest known defects** — including a boundary failure case where cluttered backgrounds persist in 1-step image-to-video mode.

## Benchmark Summary (`benchmark-2027-01` + Jewelry — 10 raw runs across 6 scenarios)

| ID | Category | Preset / Test | Render Time | Size | Audio (mean / max) | Text Fidelity | Verdict | Folder |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `VG-ROASTLAB-001` | Packaging | Packaging & Label Alive (`720p`, `10 cr`) | `70s` | `3.6 MB` | `-60.9 / -45.3 dB` | `10/10` | **PASS** | [packaging-coffee](./benchmarks/packaging-coffee/) |
| `VG-AURASTUDIO-002` | Poster | Static Ad / Poster to Video (`720p`, `10 cr`) | `55s` | `2.1 MB` | `-46.3 / -25.9 dB` | `10/10` | **PASS*** | [static-poster](./benchmarks/static-poster/) |
| `VG-MIDNIGHTPULSE-003` | Flyer | Event Flyer / Party Promo (`720p`, `10 cr`) | `55s` | `2.8 MB` | `-18.0 / -6.9 dB` | `10/10` | **PASS** | [event-flyer](./benchmarks/event-flyer/) |
| `VG-SOLIS-004` | Perfume (boundary) | Luxury Splash (1-step I2V, `720p`, `10 cr`) | `40s` | `5.5 MB` | `-63.4 / -33.3 dB` | `10/10` | **CONDITIONAL** | [perfume-splash-boundary](./benchmarks/perfume-splash-boundary/) |
| `VG-SMARTPHONE-005A` | Smartphone | Controlled Dolly + Arc (`720p`, `10 cr`) | `45s` | `1.95 MB` | `-19.3 / -5.7 dB` | `10/10` | **PASS_WITH_NOTES**** | [smartphone-fidelity](./benchmarks/smartphone-fidelity/) |
| `VG-SMARTPHONE-005B` | Smartphone (stress) | `360°` Spin + Hand Pickup (`720p`, `10 cr`) | `42s` | `2.87 MB` | `-17.6 / -4.5 dB` | `4/10` | **FAIL_BOUNDARY**** | [smartphone-fidelity](./benchmarks/smartphone-fidelity/) |
| `VG-SMARTPHONE-005C` | Smartphone (`480p`) | Controlled Dolly + Arc (`480p`, `5 cr`) | `39s` | `0.76 MB` | `-21.3 / -6.2 dB` | `8/10` | **PASS_DRAFT_ONLY** | [smartphone-fidelity](./benchmarks/smartphone-fidelity/) |
| `VG-JEWELRY-006` | Fine Jewelry | Solitaire Diamond Ring (`720p`, `10 cr`) | `54s` | `5.55 MB` | `-23.7 / -12.2 dB` | `N/A` | **PASS** | [jewelry-fidelity](./benchmarks/jewelry-fidelity/) |
| `VG-JEWELRY-007` | Fine Jewelry | Gold Sunburst Necklace (`720p`, `10 cr`) | `48s` | `3.36 MB` | `-33.5 / -19.6 dB` | `N/A` | **PASS_WITH_NOTES** | [jewelry-fidelity](./benchmarks/jewelry-fidelity/) |
| `VG-JEWELRY-008` | Fine Jewelry | Emerald Drop Earrings (`720p`, `10 cr`) | `42s` | `1.95 MB` | `-28.4 / -12.3 dB` | `N/A` | **PASS_WITH_NOTES** | [jewelry-fidelity](./benchmarks/jewelry-fidelity/) |

_*`VG-AURASTUDIO-002`: hollow gold ring emblem filled into a solid brushed-gold disc mid-clip; all typography stayed sharp._
_**`VG-SMARTPHONE-005A/B`: `005A` preserved all 3 lenses & `NOVA X1` text sharply, with brief synthetic cyan lens glow at `t=3.6s` and 2 invented left-edge buttons at `t=4.8–5.8s`; `005B` smoothly invented an entire front screen/wallpaper without a front-photo reference plus floating fingers at `t=2.4s`._

## Video Walkthroughs
- **Ep10 (4 Real Product Photos Into AI Video Ads)**: https://www.youtube.com/watch?v=p1RKLA2Omro
- **Official Comparison Guide (1st-party lab + official docs)**: https://vidgenly.com/guides/best-ai-product-video-generator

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
- `benchmarks/` — 6 product scenarios / 10 raw runs (`input.jpg`, `output.mp4`, `contact-sheet.jpg`, `prompt.txt`, `metadata.json`, `evaluation.md`)
- `comparisons/comparison-matrix.csv` — machine-readable summary table
- `methodology/` — testing method, scoring rubric, and known capability boundaries

## Try It Live
- **AI Product Video Ad Studio** (1-click presets + 2-step Studio Cleanup): https://vidgenly.com/ai-product-video-ad
- **Free AI Image to Video** (5 welcome credits, 7 days): https://vidgenly.com/image-to-video/free
- **Free Video Last Frame Extractor** (browser-local, zero upload): https://vidgenly.com/extract-last-frame-from-video
- **Free AI Video Prompt Generator**: https://vidgenly.com/ai-video-prompt-generator
- **Open Prompt Library**: https://github.com/vidgenly/awesome-image-to-video-prompts
