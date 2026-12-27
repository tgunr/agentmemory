---
type: CommandRun
title: Ran inspect_all.py on DXF PNG inlay images
description: Batch inspection of all 1.dxf.png.. images in scratch/inlay_investigation
resource: agentmemory://observation/obs_mx99wtey_81ded6b12441
tags: ["DXF inlay inspection", "image segmentation", "component analysis", "commandrun"]
timestamp: 2026-12-04T17:44:30.442274+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 4
confidence: 1
---
# Summary

Ran the inlay investigation script inspect_all.py over the DXF PNG set. Results show consistent 400x786 images with a rectangular frame (id 2 background), no color/contrast issues, and per-image inner/selected component counts. Full output was truncated, so only the first several images' metrics are captured.

## Facts
- All inspected images are 400x786 pixels.
- colors_bad=0 and lowContrast=false for every image shown.
- Frame detected on all shown images: bbox [11,21,379,744], rectangularity 1.0, light_n=ring_n=2222, no_frame=false.
- background_id=2 consistently.
- inner_count varies (e.g., 121, 162, 215, 73); inner_pct ranges ~77-83%.
- selected_count/selected_pct vary (e.g., 120/24.71%, 161/28.74%, 214/20.20%).
- Largest component is consistently id 2 (the frame interior), area ~108k-183k px, ~34-58%.
- Output was truncated; not all images' results shown.

## Concepts
- DXF inlay inspection
- image segmentation
- component analysis

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/inspect_all.py`

_Importance: 4 · Confidence: 1_
