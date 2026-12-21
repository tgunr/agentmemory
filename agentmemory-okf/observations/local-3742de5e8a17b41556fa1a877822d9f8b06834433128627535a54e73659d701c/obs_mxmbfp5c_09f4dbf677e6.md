---
type: file_write
title: Create composite.py for 5.1:1 long-panel silhouette
description: Script crops a 3:1 concept band, mirror-stretches wings to 5.1:1, and outputs a 1-bit mask
resource: agentmemory://observation/obs_mxmbfp5c_09f4dbf677e6
tags: ["image processing with numpy and PIL", "aspect ratio scaling and mirror stretching", "LANCZOS resampling", "1-bit binarization thresholding", "long panel silhouette design", "file_write"]
timestamp: 2026-12-13T20:48:11.280772+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 6
confidence: 1
---
# Summary

A Python script was created to generate a long-panel silhouette from an existing 3:1 concept band by cropping the band, mirror-stretching wing sections to reach a 5.1:1 aspect ratio, and binarizing the result. This supports a design workflow where the 5.1:1 panel geometry must match multiple DXF files.

## Facts
- Script written to /tmp/lp5/composite.py (1550 bytes, verified, lint ok)
- Source image: /Volumes/design/Etsy/4_longpanel/concepts/02c_band_raw.png
- Output: /tmp/lp5/02_art_5x1.png
- TARGET_RATIO = 399.8/78.4 = 5.100, matching dxf files 1.dxf through 4.dxf
- BAND crop = (245, 905, 18, 2027) as (r0, r1, c0, c1)
- WING_STRETCH = 1.35 to prevent mirrored wings from reading as a copy
- Algorithm: grayscale numpy array, crop band, compute width W = h*5.1, split left/right wings, LANCZOS-resize mirrored columns with mirror axis at seam, threshold at 128 for 1-bit mask
- Metadata printed: W, h, wl, wr, src_l, src_r plus output shape and resulting ratio

## Concepts
- image processing with numpy and PIL
- aspect ratio scaling and mirror stretching
- LANCZOS resampling
- 1-bit binarization thresholding
- long panel silhouette design

## Files
- `/tmp/lp5/composite.py`
- `/Volumes/design/Etsy/4_longpanel/concepts/02c_band_raw.png`
- `/tmp/lp5/02_art_5x1.png`

_Importance: 6 · Confidence: 1_
