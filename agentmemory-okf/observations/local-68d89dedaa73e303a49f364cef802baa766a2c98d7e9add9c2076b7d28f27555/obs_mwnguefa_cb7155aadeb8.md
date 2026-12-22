---
type: CommandRun
title: Analyzed ink bounding boxes on card-back proof image
description: Python/PIL script measured ink regions across labeled bands in card-back-proof-600dpi.png
resource: agentmemory://observation/obs_mwnguefa_cb7155aadeb8
tags: ["PIL image bounding box analysis", "DPI to mm conversion", "print layout verification", "commandrun"]
timestamp: 2026-11-19T11:27:39.138159+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 3
confidence: 1
---
# Summary

A PIL-based Python script analyzed card-back-proof-600dpi.png, cropping predefined bands and reporting ink bounding boxes in millimeters. The output confirms ink presence across all CNC/LASER/EPOXY/MODEL rows plus rule and strip regions, providing layout verification for the card back design.

## Facts
- Image dimensions: 2100x1200 px = 88.90 x 50.80 mm at 600 DPI (SC=600/25.4)
- All ink bbox: x 4.50..84.38 mm, y 6.00..44.99 mm, inkW=79.88, inkH=38.99
- Sections measured: CNC, LASER, EPOXY, MODEL (full row, label at x 4.50..28.80, example at x 28.80..84.38)
- Rule band: y 36.00..37.61 mm, inkH=1.61 mm; Strip band: y 40.40..44.00 mm, inkH=3.60 mm
- Exit code 0; no NO INK reports; command auto-approved via saved 'always' approval
- Working directory: /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back

## Concepts
- PIL image bounding box analysis
- DPI to mm conversion
- print layout verification

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/card-back-proof-600dpi.png`

_Importance: 3 · Confidence: 1_
