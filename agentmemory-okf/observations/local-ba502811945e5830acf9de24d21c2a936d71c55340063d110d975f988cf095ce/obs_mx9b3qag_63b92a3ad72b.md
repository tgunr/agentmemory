---
type: Observation
title: Browser test: black backing and nested inlay islands
description: Solid vs random grid-style preview on Floral-black.html in carlton-stage-regression
resource: agentmemory://observation/obs_mx9b3qag_63b92a3ad72b
tags: ["browser automation", "canvas pixel sampling", "grid-style solid and random", "inlay preview", "nested islands", "black backing", "observation"]
timestamp: 2026-12-04T18:17:52.600842+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 6
confidence: 1
---
# Summary

A browser automation script loaded a floral black design page, switched between solid and random grid styles, and sampled canvas pixels to verify black backing and nested inlay islands. Results show contrasting inlay colors in both modes with black surround and island pixels retained.

## Facts
- browser_exec ran in session carlton-stage-regression against http://127.0.0.1:18753/Floral-black.html.
- Test created a 100x100 canvas with white fill and nested black stroke rectangles at (4,4,92,92), (20,20,20,20), (26,26,8,8), and (60,60,20,20), assigned it to the .design dataset.thumb and dataset.visible, then clicked solid and random grid-style controls.
- Solid grid style returned status "Approximate inlay preview"; outside, backing, outline, and island pixels were black [0,0,0,255], while inlay at (23,23) and second inlay at (70,70) were red [255,0,0,255].
- Random grid style returned status "Approximate inlay preview"; backing and outline were black, first inlay at (23,23) was [0,192,128,255], island was black, and second inlay at (70,70) was [160,82,45,255].
- Command completed with exit_code 0 and no error; browser_exec duration was 14682 ms.

## Concepts
- browser automation
- canvas pixel sampling
- grid-style solid and random
- inlay preview
- nested islands
- black backing

_Importance: 6 · Confidence: 1_
