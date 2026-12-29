```
# Terrain passes: handoff (27 Dec 2026)

Simulator: https://claude.ai/artifact/8Un7FY14QCvF1Sr2ZYcUSj (version 1798388840-0985)
File: `terrain-passes.html`, a single WebGL2 page. Needs `EXT_color_buffer_float`.

## Goal
A GPU image of uniform, adjustable resolution goes through passes, each with its own controls, and is shown as a shaded 3D heightfield.

## Pipeline
Image -> Noise -> Snow (accumulate, then Settle) -> Viewport

Passes rerun only from the one you change. Snow and Settle run progressively across frames.

| Pass | Controls (defaults) |
|---|---|
| Image | resolution 128 to 2048 (512), base height 0 |
| Noise | scale 3, octaves 8, roughness 0.5, lacunarity 2, amplitude 0.3, seed 1 |
| Snow | iterations 40, depth 0.0015, diffusion 0.04, settle iterations 10, flow steps 24, friction 0.3, repose 36°, settled 0.5 |
| Viewport | mesh 256/512/1024, height scale 1, uniform colour or texture value |

## Math
- **Noise:** h += amp · (0.5 + 0.5 · fbm), Perlin, octaves stop at the Nyquist limit (f > res/2).
- **Snow:** h' = max(G(h) + d, rock). G is a separable Gaussian with σ² = diffusion² · d per iteration (image width = 1), so σ² grows with total depth.
- **Layers:** rock is the Snow pass input; snow = max(h - rock, 0).
- **Loose snow:** m = min(snow, 4 · max(tan θ - tan θr, 0) · Δx), kept with random chance `settled` per settle iteration.
- **Flow (user's spec):** each pixel is one parcel: index from pos; pos += normalize(vel); gradient at index; vel *= 1 - friction; vel += downhill gradient if steep or already moving. It stops on gentle ground when slow.
- **Deposit:** parcels are drawn as points, additively blended into an R16F texture, then h' = h - m + deposits (R32F).
- **Relax:** 8 steps per settle iteration; equal and opposite flux between 4 neighbours above the repose drop, limited by the giver's snow.

## History
1. Built Image, Noise, Snow and the viewport.
2. Added Settle inside Snow, and clamped the surface to stay above bedrock.
3. User reported: with settle iterations > 0, snow accumulates and then the terrain flattens to 0.0.
4. Not reproduced in software rendering, which showed spikes up to 3.76 instead. Changed to R16F deposits, excess-only parcels and relaxation.

## Bedrock clamp (version 1798390982-f1ae, latest)
h = max(bedrock, h) after every 2D snow sub-step and every settle flow step. Untested. Uniform colour shades snow and rock the same, so exposure shows only in shape.

## Drain and flatten (version 1798390783-e2df, latest)
Goal: avalanche or mass wasting; snow collects flat in pits and noise peaks are exposed. Substeps now compare neighbours at stride 16 down to 1 pixel (coarse to fine, same 1/8 bound, off-grid neighbours skipped). Defaults: settle 30, flow steps 24, repose 2°, settled 1. Long strides can jump narrow ridges. Untested.

## Spike fix (version 1798390337-c4ef, replaces the release and travel rules below)
Reported: spikes, worse with many settle iterations and low repose. Now each flow step is a full grid update: m = min(snow, 0.125 · max(drop - tan θr · l, 0)) moves one pixel to the steepest of 8 neighbours. At most 8 donors, so a receiver cannot exceed its highest donor. Friction removed. Untested.

## Settle now (version 1798389881-d8a0, replaces the Flow, Deposit and Relax math above)
Requested: landslide-style advection, no relax. Each pixel releases m = min(snow, 0.5 · max(drop - tan θr · l, 0)) toward its steepest of 8 neighbours. The parcel walks strictly downhill while E = (1 - friction) E + drop - tan θr · l stays positive, for at most `flow steps`. h' = h - m + deposits. Untested.

## Status (of the earlier version)
- Headless SwiftShader at 512, defaults: heights 0.151 to 0.279, mean unchanged, screenshot looks correct.
- **Not confirmed on the user's device.** The flattening cause (32-bit float blending) is a hypothesis.
- Not tested: other resolutions since the fix, extreme settings, mobile, frame rate.

## If it still flattens
Get the bottom-left status line, device, browser and any on-page shader error. Then check `gl.getError()` after each settle draw and whether the WebGL context was lost.

## Working preferences
Keep usage low and tests light; reuse the existing harness. Treat the work as math or physics expressed in code. Upload handoffs as artifacts.
```