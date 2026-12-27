---
type: file_edit
title: Feather cut-out rim in make_animal_svgs.py
description: Updated alpha generation to anti-alias the 1px cut-out edge
resource: agentmemory://observation/obs_mxilu950_01dbbae66eeb
tags: ["NumPy alpha masking", "image feathering", "anti-aliasing", "file_edit"]
timestamp: 2026-12-11T06:28:21.828064+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

The patch modifies the cut-out alpha generation so interior pixels remain fully transparent while a 1px rim is partially opaque based on pixel brightness. This should reduce hard white fringes at the cut-out edge and improve anti-aliasing.

## Facts
- File: /Volumes/projects/Products/LaserUV/work/Kids/memory-animals/make_animal_svgs.py
- Changed alpha from uint8 binary visibility mask to int32 before feathering
- Added 1px ring detection using np.roll on the visibility mask in both axes
- Set ring alpha from minimum RGB value: np.clip((255 - v[ring]) * 255 // 40, 0, 255)
- Final alpha is cast back to uint8 before building the RGBA image

## Concepts
- NumPy alpha masking
- image feathering
- anti-aliasing

## Files
- `/Volumes/projects/Products/LaserUV/work/Kids/memory-animals/make_animal_svgs.py`

_Importance: 5 · Confidence: 1_
