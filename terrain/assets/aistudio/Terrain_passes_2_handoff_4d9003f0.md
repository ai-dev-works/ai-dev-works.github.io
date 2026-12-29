```
# Terrain passes 2: handoff (28 Dec 2026)

Simulator: https://claude.ai/artifact/TZ1LaJtwrnGWoz3PzVN5P3
Original (untouched): https://claude.ai/artifact/8Un7FY14QCvF1Sr2ZYcUSj and handoff https://claude.ai/artifact/LrMgJU52qLqBzMzg9FavkC (it holds the full notes on the Snow pass).

## Pipeline
Image -> Noise -> Passes (Snow, Sand; toggle and swap order) -> Viewport.
The second pass takes the first pass's output as its bedrock, so it cannot move the layer below. The mesh reads original rock, first-layer surface (`mid`) and final surface for layer colors.
Sand is off by default. Both passes share the accumulation loop (diffusion, deposit, snow line, melt) with separate settings.

## Barchan solver (Sand settle), state = (h, c)
c is the sand height in the air; one hop is at most one texel (periodic edges).
1. Shear: tau = A (ln2/pi) sum_k [s(x - xi_k u) - s(x + xi_k u)] + B s(x), xi_k = L 2^k / 4, k = 0..5, L = satLen * n, s = slope along wind u.
2. Saturated load: qs = Q' clamp(1 + tau, 0, 3), Q' = flux * windStrength * n / 512.
3. Exchange: E = (qs - c) min(1, 1/L), E <= sand. In a shadow (upwind surface above the shadow-angle line) E = -c. h -= E, c += E.
4. Advection: conservative bilinear splat of c along the wind map.
5. Slip faces: two pairwise avalanche draws above the slip angle (0.1 excess, capped at giver sand / 8).
Iterations x transport steps = 30 x 24 = 720 steps by default. A dune of height H moves about flux / (512 H) image widths per step.
Seed bumps scales the sand by 1 +/- rough * value noise at the start (this one changes mass slightly).
After the last iteration fc holds the transport vector so the Settle velocity color mode works.

This is a simplified Werner/Kroy-style model: the shear term is a truncated 1D Hilbert transform along the wind, not the full 2D solution.

## Tuning for barchans
Abundant sand gives transverse ridges. For separate crescents use less sand (lower Sand depth or iterations), flat ground (Noise off or low amplitude), steady wind (randomness 0), then adjust Seed bumps and iterations.

## Checks
Vite build passed. One headless SwiftShader load at 128 with Sand only reached idle with no shader errors (only the web font failed offline); the view showed ridges with slip faces. Not checked: the user's device, 512+ performance, Snow + Sand together, swap order, isolated barchans, mass conservation measurement, the velocity color mode. The Helium unit tests were not rerun.

## Rebuild
Put `src/*.txt` back (engine, params, shaders, settleMath in src/terrain; ControlPanel in src/components; index.html at the root), then `npm i react@19 react-dom@19 lucide-react vite@7 @vitejs/plugin-react@5 tailwindcss@4 @tailwindcss/vite@4`, `npx vite build`, `python3 inline.py`.

## Preferences
Keep usage low and tests light; treat the work as math or physics expressed in code; upload handoffs as artifacts.

## Wind randomness (updated 28 Dec 2026)
The wind map was two independent noise channels renormalised to unit length, which creates sources and sinks where material spiked. It is now curl of fast Perlin fBm (quintic fade, analytic gradient): w = mix(base, 0.6 (dn/dy, -dn/dx), r), so div w = 0. It is not renormalised, so speed varies. Snow flux scales with min(|w|, 1.5); sand hop is w, capped at one texel; sand saturated load does not depend on |w|.
One SwiftShader run at 128, both passes, randomness 1, scale 2: max layer thickness went from 0.301 to 0.179, with no large spikes in the view. Closed or wrapped edges can still collect or jump material. Not checked: the user's device, higher resolutions, animated wind.
```