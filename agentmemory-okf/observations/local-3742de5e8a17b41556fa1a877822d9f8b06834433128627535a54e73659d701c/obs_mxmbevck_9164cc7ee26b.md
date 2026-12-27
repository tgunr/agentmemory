---
type: CommandRun
title: Probed dark-pixel density of 02c_band_raw.png
description: Temporary probe.py run with uv, numpy, and PIL
resource: agentmemory://observation/obs_mxmbevck_9164cc7ee26b
tags: ["image processing", "bounding box", "numpy", "PIL", "commandrun"]
timestamp: 2026-12-13T20:47:32.660345+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 3
confidence: 1
---
# Summary

A temporary NumPy/PIL probe measured row and column dark-pixel densities for the raw long-panel concept image. The results show a dense central dark band with blank margins, useful for estimating crop or bounding-box bounds. No files were modified except the temporary probe script.

## Facts
- Image /Volumes/design/Etsy/4_longpanel/concepts/02c_band_raw.png is 2035x915 pixels in grayscale
- Near-solid dark band has about 0.98 dark-pixel density across a central row range
- Vertical dark-pixel density is about 0.57 across a central column range
- Outer margins are mostly blank on all sides
- The probe script defined a runs() helper but did not call it

## Concepts
- image processing
- bounding box
- numpy
- PIL

## Files
- `/Volumes/design/Etsy/4_longpanel/concepts/02c_band_raw.png`
- `/tmp/lp5/probe.py`

_Importance: 3 · Confidence: 1_
