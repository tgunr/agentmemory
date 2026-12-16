---
type: file_edit
title: Update documentation for gold renderer and thumbnail repair
description: Updating documentation for carltoncrafted-website
resource: agentmemory://observation/obs_mxoshzgw_dae66b6d0d1b
tags: ["gold renderer", "thumbnail repair", "derived cache", "luminance spread", "LUT (Look-Up Table)", "dxf rendering", "file_edit"]
timestamp: 2026-12-15T14:21:23.792450+00:00
source: agentmemory
session_id: local-8eb731d20960134b861630891c444dd2217b4389f92180352473176166d71a69
importance: 5
confidence: 1
---
# Summary

The documentation was updated to detail the complex two-path gold rendering logic and the specific technical procedure for manual thumbnail repair. This includes technical thresholds for texture detection and warnings about cache management and manifest accuracy.

## Facts
- Gold renderer implements two paths: Ground path (line artwork) and Texture path (full-bleed textures/photos).
- Texture path triggers when <25% pixels are flat and no ground candidate holds >15% flat pixels.
- Thumbnails are a derived cache located in /beta/design/PanelWebcache/thumbs, managed by .render-state.json.
- Repairing a thumbnail requires rendering the source via ezdxf + matplotlib in ~/.venvs/dxf-render.
- Thumbnail URLs lack cache-busters, requiring hard refreshes on replacement.
- Manifest paths must be trusted over category names (e.g., Flow design is under /Carved/ not /Flow/).

## Concepts
- gold renderer
- thumbnail repair
- derived cache
- luminance spread
- LUT (Look-Up Table)
- dxf rendering

## Files
- `/beta/design/PanelWebcache/thumbs`

_Importance: 5 · Confidence: 1_
