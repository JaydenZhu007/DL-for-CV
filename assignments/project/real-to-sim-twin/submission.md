# Real-to-Sim Twin: submission

**Object:** a Colgate Total toothpaste box (printed paperboard with the tube inside), 197 x 48 x 41 mm, 190 g.

**Drive folder (view-only):** PASTE-YOUR-LINK-HERE

**Fallbacks:** none. Every stage (1, 2, 3, 4, 4b, 5 and 6) ran on my own object and passed.

## Shortfalls

1. **The mesh is too thick.** The mesh's box is 48.2 x 57.1 x 200.8 mm, but my ruler says 41 x 48 x 197 mm. The length is only 1.9% off, so the stage 1 scale is fine, but the width and height are 18.9% and 17.5% too big. The mesh volume is 426 mL against about 388 mL for the ruler box (+10%). This comes from stage 3: the fused surface sits a few millimeters outside the real faces, and the mesh also has dents (22.6% of test rays crossed the surface more than twice). Because of this, stage 5's density (446 kg/m^3) is too low and the inertia is too big.

2. **The textured mesh looks much worse than the splat.** On the held-out frames the 3DGS splat scores 23.54 dB / LPIPS 0.034, but the textured mesh only scores 12.67 dB / 0.246 (15.40 dB after gain matching). This comes from stage 4: the baked albedo is blurry and has no lighting, and Marigold-IID's per-photo guesses didn't agree with each other. Under my second lamp the mesh scored only 12.04 dB / LPIPS 0.404.

3. **The materials are guessed, not measured.** Stage 4 gave the paper box a mean metallic value of 0.42, which is wrong for paper, so the export set metallic to 0. Stage 4b's refined maps looked better under the capture light (17.09 dB relit) but did worse under my second lamp (10.22 dB vs 12.04 dB for the bake), because the albedo and the light can't be separated from my photos alone.
