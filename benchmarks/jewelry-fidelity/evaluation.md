# VG-JEWELRY-006 / 007 / 008 — Fine Jewelry `720p Clean HD` Fidelity Benchmark

> **Disclosure**: First-party benchmark published by the **VidGenly** team ([vidgenly.com](https://vidgenly.com/templates/jewelry-product-video-ad) — browser-only web studio; **no official Google Play or iOS app**). All 3 videos are single-attempt, unedited `RAW_AI_OUTPUT` renders (`10 cr` each, `2026-12-28`).

## Why Jewelry Is Hard for AI Video
Prongs, pavé melee diamonds, fine cable chains, symmetrical earring pairs, and crisp step-cut facets instantly expose warping and flickering.

## Summary Matrix (`2026-12-28`, `720×1280`, `9:16`, `6.04s`, `attempts: 1`)

| ID | Piece | Render / Size | Credits | Audio (`mean / max`) | Key Observation | Verdict |
| :--- | :--- | :---: | :---: | :---: | :--- | :---: |
| **`VG-JEWELRY-006`** | Solitaire Diamond Ring | `54s` / `5.55 MB` | `10` | `-23.7 / -12.2 dB` | `4/4` claw prongs + pavé band locked; warm starburst sparkle | **`PASS`** |
| **`VG-JEWELRY-007`** | Gold Sunburst Medallion Necklace | `48s` / `3.36 MB` | `10` | `-33.5 / -19.6 dB` | Sunburst engraving razor-sharp; input chain Y-branch stayed anchored | **`PASS_WITH_NOTES`** |
| **`VG-JEWELRY-008`** | Emerald & Gold Drop Earrings | `42s` / `1.95 MB` | `10` | `-28.4 / -12.3 dB` | Strict left/right symmetry; AI inferred French-wire hooks on rear arc (`t=3.6–5.8s`) | **`PASS_WITH_NOTES`** |

## Honest Defects & Practical Rules for Jewelry Sellers
1. **Diamond glints lean warm (`006`)**: Natural starburst flares at `t=1.2/3.6/5.8s` look commercial-ready for social feeds, though slightly warmer/golden than pure white-light dispersion.
2. **Input chain flaws persist (`007`)**: Our synthetic necklace input had a subtle Y-branch on the right-side chain (image generator returned `503` on retry). Image-to-video anchored it cleanly without melting links — inspect static jewelry photos carefully before animating.
3. **Unseen backs get guessed (`008`)**: During the `15°` arc, the model invented thin curved ear hooks behind the brushed gold studs. If your real earrings use post backs, stick to gentle front push-ins (`≤ 5–10°`).
4. **Audio level varies by scene**: Ring (`-23.7 dB`) and earrings (`-28.4 dB`) are softly audible; necklace (`-33.5 dB`) is quiet room tone — layer licensed luxury music if posting sound-on.
