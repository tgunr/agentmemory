---
type: Error
title: NumPy shape mismatch in composite.py while attaching wing to canvas
description: Compositing script /tmp/lp5/composite.py failed with a broadcasting error during a 3366x660 canvas build
resource: agentmemory://observation/obs_mxmbfj3t_748b86ec7a17
tags: ["NumPy broadcasting error", "image compositing", "Pillow and NumPy via uv", "sips image dimension inspection", "error"]
timestamp: 2026-12-13T20:48:03.449179+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 4
confidence: 1
---
# Summary

The compositing script printed expected canvas and wing dimensions, then crashed while copying the wing slice into the right side of the canvas because the computed slice length was one pixel wider than the wing array. This blocks verification of the final image dimensions and must be fixed by aligning slice indices (e.g. the +1 bound) before re-running.

## Facts
- Command: cd /tmp/lp5 && uv run -q --with pillow --with numpy python composite.py && sips -g pixelWidth -g pixelHeight 02_art_5x1.png
- Pre-composite diagnostics: band is 2009 x 660, interior 2009 x 660, edge darkness L/R/T/B all 1.0, canvas 3366 x 660 (ratio 5.1), wing is 678 px wide extending from 502 px of the art edge
- Failure: ValueError at composite.py line 52 in main() — could not broadcast input array of shape (660,678) into shape (660,679); traceback line 68 calls main()
- Process exited with code 1, so the sips pixel dimension check on 02_art_5x1.png never ran

## Concepts
- NumPy broadcasting error
- image compositing
- Pillow and NumPy via uv
- sips image dimension inspection

## Files
- `/tmp/lp5/composite.py`
- `/tmp/lp5/02_art_5x1.png`

_Importance: 4 · Confidence: 1_
