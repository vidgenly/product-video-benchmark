# Observed Capability Boundaries (Honest Notes)

Based on internal QA runs plus production frame audits, these 4 boundaries apply to single-step 6-second image-to-video generation:

1. **Messy background replacement**: Single-step image-to-video anchors to the uploaded scene — desks, cables, and laptops remain unless you use a clean base image or VidGenly's 2-step **Studio Cleanup** backdrop swap first.
2. **Tiny packaging text at 480p vs 720p**: Micro-font ingredient lines soften at 480p; use **720p Clean HD** for commercial ads with fine typography.
3. **Too many motions inside 6 seconds**: Packing 4–6 sequential actions or text reveals into one 6s prompt increases motion drift. Keep prompts to `≤2` clean motions and chain Shot #2 via **Continue Scene (+6s)** or the [Video Last Frame Extractor](https://vidgenly.com/extract-last-frame-from-video).
4. **Fine hollow geometric emblems**: Very thin wireframe rings or micro-icons (e.g., `VG-AURASTUDIO-002`) can occasionally fill into solid metallic shapes mid-sweep.
