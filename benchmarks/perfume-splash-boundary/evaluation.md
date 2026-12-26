# VG-SOLIS-004 — Luxury Tabletop / Splash Ad (1-step I2V boundary)

> **Disclosure**: First-party benchmark published by the VidGenly team ([vidgenly.com](https://vidgenly.com/ai-product-video-ad)). Raw unedited AI output (`RAW_AI_OUTPUT`).

## Specs & Measurements
- **Date**: `2026-12-24`
- **Resolution / Aspect**: `720×1280` (`9:16`), `24 fps`, `6.04s`
- **Render Time / File Size**: `40s` / `5.5 MB`
- **Credits Consumed / Attempts**: `10 credits` / `1` (first try)
- **Native Audio Levels**: `mean -63.4 dB` / `max -33.3 dB`
- **Verdict**: **`CONDITIONAL`**

## Evaluation
- **Text / Label Fidelity**: `10/10`
- **Contour / Layout Lock**: `10/10_bottle_background_retained`
- **Summary**: SOLIS label and bottle silhouette stayed crisp with realistic splash physics, but cluttered background objects persisted in 1-step mode — published intentionally to document this real boundary.

## Known Issues / Honest Notes
- 1-step image-to-video anchors strictly to the original background: the messy wooden desk, USB cable, and laptop from the input photo were NOT removed automatically.
- Resolution: use a clean studio photo first OR run the automated 2-step Studio Cleanup backdrop swap before rendering the video.
- Native ambient audio is very quiet (-63.4 dB mean / -33.3 dB max).

## Reproduce
- Input image: `input.jpg` (copyright-free synthetic test asset)
- Prompt: `prompt.txt`
- Contact sheet: `contact-sheet.jpg`
- Raw output: `output.mp4`
