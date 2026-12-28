# Changelog

## benchmark-2027-01 (2026-12-28)
- Added **Smartphone Hardware Fidelity Stress Test (`VG-SMARTPHONE-005`)** — 3 raw single-attempt runs from one copyright-free `756×1344` studio photo (`NOVA X1`):
  - `VG-SMARTPHONE-005A`: `720p Clean HD` (`720×1280`, `10 cr`, `45s`, `-19.3 / -5.7 dB`) controlled arc — **`PASS_WITH_NOTES`** (brief cyan glow halo at `t=3.6s`, 2 invented opposite-edge buttons at `t=4.8–5.8s`).
  - `VG-SMARTPHONE-005B`: `720p Clean HD` (`720×1280`, `10 cr`, `42s`, `-17.6 / -4.5 dB`) `360°` spin + hand pickup stress test — **`FAIL_ACCURACY_BOUNDARY`** (invented unseen front screen/wallpaper, floating fingertips at `t=2.4s`).
  - `VG-SMARTPHONE-005C`: `480p Fast` (`400×736`, `5 cr`, `39s`, `-21.3 / -6.2 dB`) controlled arc — **`PASS_DRAFT_ONLY`** (softened engraved text + longer cyan glow vs `720p`).
- Added **Fine Jewelry `720p Clean HD` Fidelity Benchmark (`VG-JEWELRY-006/007/008`)** — diamond ring (`PASS`), gold sunburst medallion necklace (`PASS_WITH_NOTES`, input Y-branch caveat disclosed), and emerald drop earrings (`PASS_WITH_NOTES`, inferred French-wire hooks on rear arc). Now **10 raw runs across 6 scenarios**.
- Added YouTube Ep10 walkthrough link (`https://www.youtube.com/watch?v=p1RKLA2Omro`) and updated `comparison-matrix.csv`.

## benchmark-2026-12 (2026-12-26)
- Initial public release with 4 verifiable `720×1280` `9:16` commercial preset benchmark runs (`VG-ROASTLAB-001`, `VG-AURASTUDIO-002`, `VG-MIDNIGHTPULSE-003`, `VG-SOLIS-004`), raw MP4s, contact sheets, measured audio loudness, and honest capability boundary documentation.
