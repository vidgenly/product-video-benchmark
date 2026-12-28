# VG-SMARTPHONE-005 — Hardware Fidelity Stress Test (`720p` vs `480p` vs `360° Spin`)

> **Disclosure**: First-party benchmark published by the **VidGenly** team ([vidgenly.com](https://vidgenly.com/ai-product-video-ad) — browser-only web studio; **no official Google Play or iOS app**). Every `output.mp4` is `RAW_AI_OUTPUT` (zero editing, upscaling, or audio dubbing).

## Why Smartphones Break AI Video Tools
Unlike soft lifestyle scenes, consumer hardware exposes every AI weakness immediately: exact lens count, triangular island geometry, tiny engraved typography (`NOVA X1`), tactile side buttons, and rigid titanium edges. All three runs below start from the exact same copyright-free synthetic `756×1344` (`9:16`) studio photo (`input.jpg`).

## Run Comparison Matrix (`2026-12-28`, `attempts: 1` each)

| Run ID | Mode & Cost | Resolution | Render / Size | Audio (`mean / max`) | Checkpoints Passed | Verdict |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **`VG-SMARTPHONE-005A`** | `720p Clean HD` · `10 cr` (controlled arc) | `720×1280` | `45s` / `1.95 MB` | `-19.3 / -5.7 dB` | `5/7` crisp, `2` minor defects | **`PASS_WITH_NOTES`** |
| **`VG-SMARTPHONE-005B`** | `720p Clean HD` · `10 cr` (`360°` spin + hand) | `720×1280` | `42s` / `2.87 MB` | `-17.6 / -4.5 dB` | Hallucinated front screen | **`FAIL_ACCURACY_BOUNDARY`** |
| **`VG-SMARTPHONE-005C`** | `480p Fast` · `5 cr` (same prompt as 005A) | `400×736` | `39s` / `0.76 MB` | `-21.3 / -6.2 dB` | `4/7` crisp, softer text + longer glow | **`PASS_DRAFT_ONLY`** |

## 7-Point Smartphone Fidelity Rubric

| Checkpoint | Run A (`720p` Controlled) | Run B (`720p` Spin + Hand) | Run C (`480p` Controlled) |
| :--- | :--- | :--- | :--- |
| 1. Camera count (`3` lenses + flash + LiDAR) | **PASS** (all 6 frames) | **PARTIAL** (rotated away after `t=1.2s`) | **PASS** (all 6 frames) |
| 2. Camera island geometry | **PARTIAL** (cyan glow halo at `t=3.6s`) | N/A (hidden) | **PARTIAL** (persistent glow `t=2.4–5.8s`) |
| 3. Engraved wordmark (`NOVA X1`) | **PASS** (razor sharp, exact spelling) | **DEFECT** (compressed `t=1.2s`, lost) | **PARTIAL** (spelled right, softer edges) |
| 4. Body / frame rigidity | **PASS** (no bending) | **PARTIAL** (ports shift, plinth exits) | **PASS** (no bending) |
| 5. Color consistency | **PARTIAL** (cool shift at `t=3.6s`) | **PARTIAL** (neon magenta tint) | **PARTIAL** (cool shift `t=2.4–5.8s`) |
| 6. Side buttons (`3` on right edge only) | **DEFECT** (`2` invented on left at `t=4.8–5.8s`) | **DEFECT** (shifted under hand `t=3.6–4.8s`) | **DEFECT** (`2` invented on left at `t=4.8–5.8s`) |
| 7. Screen / bezel & artifacts | **PASS** (no hands/clutter) | **FAIL** (invented entire front screen + floating fingers at `t=2.4s`) | **PASS** (no hands/clutter) |

## Key Findings for Real Product Ads
1. **Don't ask single-photo I2V to show an unseen side (`005B`)**: Without a front-screen photo, the AI smoothly flipped to a completely fictional glowing wallpaper and hole-punch camera. It looks slick at a glance, which makes it dangerous for real e-commerce listings.
2. **Avoid lighting keywords that sound like LEDs (`005A` vs `005C`)**: Writing *"cool rim light glides across the camera rings"* caused the model to draw bright glowing cyan halos around the lenses instead of subtle reflections — more strongly in `480p` (`t=2.4–5.8s`) than `720p` (`t=3.6s` only).
3. **`720p Clean HD` (`10 cr`) visibly beats `480p Fast` (`5 cr`) on micro-engraving**: `720×1280` delivers **3.1× more pixels** than `400×736`, keeping the `NOVA X1` letter bevels and lens rings markedly sharper. Use `480p` to test motion ideas cheaply, then render final ads in `720p`.
4. **Watch opposite-edge button symmetry**: Even with a clean arc, once the unseen side of a smartphone rotates into view, single-photo I2V tends to mirror buttons onto the wrong edge. Keep arcs tight (`≤ 15°`) for hardware accuracy.
5. **Measured native audio**: All 3 runs delivered social-ready native audio (`-17.6` to `-21.3 dB` mean), far louder than the coffee bag (`-60.9 dB`) in `benchmark-2026-12`.

## Reproduce
- Input image: `input.jpg` (`756×1344`, `417 KB`, copyright-free synthetic test asset)
- Each run folder contains `prompt.txt`, `metadata.json`, `contact-sheet.jpg`, and raw unedited `output.mp4`.
- Smart Director (`vidgenly-intent-judge`) automatically classified `input.jpg` as `product_clean_bg (confidence: 0.99)` and skipped Studio Cleanup (`needs_scene_swap: false`).
