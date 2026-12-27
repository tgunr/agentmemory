---
type: file_edit
title: Feathered alpha cut-out rim widened to 2px
description: Updated make_animal_svgs.py cut-out alpha generation
resource: agentmemory://observation/obs_mxiluvjs_03ec815c1894
tags: ["image processing", "alpha channel", "anti-aliasing", "numpy", "mask dilation", "file_edit"]
timestamp: 2026-12-11T06:28:50.872223+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

The cut-out alpha channel now feathers a 2px rim around visible pixels instead of 1px, using dilated mask neighborhoods to anti-alias the edge. The intensity formula was adjusted with divisor 55 to match the wider feathered transition.

## Facts
- File modified: /Volumes/projects/Products/LaserUV/work/Kids/memory-animals/make_animal_svgs.py
- Alpha feathering changed from a 1px rim to a 2px rim
- The 2px rim is computed by dilating the visible mask twice with 4-neighbor rolls
- Feather divisor changed from 40 to 55
- Patch succeeded and lint status was ok

## Concepts
- image processing
- alpha channel
- anti-aliasing
- numpy
- mask dilation

## Files
- `/Volumes/projects/Products/LaserUV/work/Kids/memory-animals/make_animal_svgs.py`

_Importance: 5 · Confidence: 1_
