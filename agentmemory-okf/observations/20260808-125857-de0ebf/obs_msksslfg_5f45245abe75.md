---
type: FileRead
title: Loaded perforated-mask optics reference for camera arrays
description: Skill "uv-printing" reference: sizing holes/pitches for printed camera grids
resource: agentmemory://observation/obs_msksslfg_5f45245abe75
tags: ["perforated mask optics", "camera array grid design", "entrance pupil", "vignetting", "f-number", "field of view", "ND filter", "diffraction grating ghost", "fileread"]
timestamp: 2026-08-08T20:00:02.423249+00:00
source: agentmemory
session_id: 20260808_125857_de0ebf
importance: 4
confidence: 1
---
# Summary

Retrieved the uv-printing skill reference on perforated-mask optics for camera arrays to establish how to size transparent holes and grid pitches without degrading imagery. The doc defines two regimes (coarse vignetting-limited holes vs fine ND/grating behavior) with concrete formulas and a worked AXIS P5655-E example yielding a worst-case 35.3 mm hole. It matters as the design basis for mask geometry and warns that regime confusion produces nonsense requirements.

## Facts
- Two regimes must be distinguished first: coarse grid (pitch ≥ entrance pupil, one hole per camera, vignetting-driven sizing) vs fine grid (pitch << entrance pupil, camera integrates many holes, mask acts as ND filter + diffraction grating not a pinhole array); applying the wrong regime is the #1 error (e.g. claiming 30+ mm holes for a mask that already works).
- Coarse formulas (mm): D_EP = f/N; half-FOV θ = atan(sensor_w/(2f)); cone footprint at mask = 2(S+T)·tan θ; d_min = D_EP + 2(S+T)·tan θ; no-cross-talk min pitch P ≥ d_min; valid hole window at pitch P = [d_min, 2P − D_EP − 2(S+T)·tan θ] (collapses to one value at P = d_min); hole smaller than D_EP becomes aperture stop with effective f/# = f/d_hole.
- Worked example AXIS P5655-E: 4.3–137.6 mm varifocal, F1.4–4.0, 1/2.8" 2 MP sensor, HFOV 58.3°–2.4°, 25.4 mm standoff; back-calculated sensor_w = 2·4.3·tan(58.3°/2) = 4.80 mm, diagonal 5.53 mm (consistent with 1/2.8"); min holes: 31.4 mm at 4.3 mm f/1.4, 17.4 mm at 25 mm f/2.0, 35.3 mm at 137.6 mm f/4.0; worst case 35.3 mm (~1.39") → holes ≥ ~1.4" for free zoom; at 40 mm pitch the tele-end valid window is 35.3–44.7 mm.
- Fine-grid formulas: square OA = π/4·(d/p)²; hex/staggered OA = π/(2√3)·(d/p)² (~15% more open at same d/p); light loss stops = −log2(OA) (uniform dimming like ND filter); first-order ghost offset Δ = f·λ/p with λ ≈ 0.55 µm, ghost pixels Δ_px = Δ/pixel_pitch; example prototype: 0.3 mm holes, 0.575 mm pitch (0.275 mm wall), 4" standoff, 100-yard subject at tele ~137.6 mm; standoff irrelevant in fine regime (document truncated at this point).

## Concepts
- perforated mask optics
- camera array grid design
- entrance pupil
- vignetting
- f-number
- field of view
- ND filter
- diffraction grating ghost
- open area fraction

## Files
- `references/perforated-mask-optics.md`

_Importance: 4 · Confidence: 1_
