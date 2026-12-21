---
type: file_edit
title: Adjust BAND and remove inset/rail bars in composite.py
description: Patch tuning image compositing layout constants for /tmp/lp5/composite.py
resource: agentmemory://observation/obs_mxmbf0fo_993589e80a9a
tags: ["image compositing", "DXF panel geometry", "layout constants", "frame inset", "file_edit"]
timestamp: 2026-12-13T20:47:39.252669+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 5
confidence: 1
---
# Summary

A patch adjusted layout constants in the image compositing script so the composite uses the source rails directly as the panel frame, without extra inset cropping or added side bars. The band was trimmed by one row and all frame-bar offsets zeroed, presumably to match the DXF panel geometry more closely. The edit applied cleanly with lint passing.

## Facts
- Patch applied successfully to /tmp/lp5/composite.py with lint status ok
- BAND changed from (245, 906, 18, 2027) to (245, 905, 18, 2027), trimming one row from the band (r1 906→905)
- INSET = 9 (px cropped inside each frame bar) removed and replaced by INSET_Y = 0, keeping source rails as the panel's own top/bottom frame
- RAIL and SIDE reduced from 13 to 0, so no extra solid top/bottom rail or left/right frame bar is added on top of source rails
- WING_STRETCH remains 1.35; script still targets TARGET_RATIO 399.8/78.4 ≈ 5.100 matching 1.dxf..4.dxf

## Concepts
- image compositing
- DXF panel geometry
- layout constants
- frame inset

## Files
- `/tmp/lp5/composite.py`

_Importance: 5 · Confidence: 1_
