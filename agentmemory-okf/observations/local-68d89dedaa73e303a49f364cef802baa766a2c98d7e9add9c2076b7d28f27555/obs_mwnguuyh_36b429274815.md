---
type: CommandRun
title: PIL image analysis script fails with crop coordinate error
description: Analyzing card-back-proof-600dpi.png label geometry
resource: agentmemory://observation/obs_mwnguuyh_36b429274815
tags: ["PIL Image.crop", "image coordinate system", "bounding box analysis", "label typography measurement", "commandrun"]
timestamp: 2026-11-19T11:28:00.560853+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 4
confidence: 1
---
# Summary

A Python PIL script was executed to analyze ink regions in card-back-proof-600dpi.png for label typography verification. It crashed immediately because the y coordinates are specified bottom-up (e.g., 84.4 mm then 46.0 mm) while PIL Image.crop requires upper < lower, producing a ValueError. The coordinate inversion affects every bbox call in the script, so no measurements were produced.

## Facts
- Python PIL script run via terminal heredoc to measure ink bounding boxes in card-back-proof-600dpi.png at 600 DPI
- Failed on first bbox call: bbox(4.5, 84.4, 5.0, 46.0) where y0=84.4 > y1=46.0, causing PIL Image.crop ValueError "Coordinate 'lower' is less than 'upper'"
- Coordinates use bottom-up y-axis but PIL expects upper < lower; all bbox calls with pattern (4.5, 28.6, y-2.4, y+0.8) have same inversion
- Script computes label widths, cap heights, x-heights, and gaps between label and example text
- Exit code 1; command auto-approved by saved 'always' approval

## Concepts
- PIL Image.crop
- image coordinate system
- bounding box analysis
- label typography measurement

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/card-back-proof-600dpi.png`

_Importance: 4 · Confidence: 1_
