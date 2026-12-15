---
type: CommandRun
title: Build and verify card-back assets
description: Running build script and performing automated ink measurement
resource: agentmemory://observation/obs_mwngwej9_12adc23da8aa
tags: ["automated visual verification", "computer vision measurement", "manufacturing tolerances", "SVG generation", "commandrun"]
timestamp: 2026-11-19T11:29:12.591322+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 5
confidence: 1
---
# Summary

The build script was executed to generate card-back design assets. A Python script then analyzed the resulting 600dpi PNG to verify ink placement, margins, and gaps for various manufacturing processes (CNC, LASER, EPOXY, MODEL) to ensure precision.

## Facts
- Generated SVG: card-back-88.9x50.8.svg
- Generated proof: card-back-proof-600dpi.png
- Measured margins: L 4.50mm, R 4.52mm, T 8.22mm, B 8.29mm
- CNC col gap: 2.93mm, LASER col gap: 7.63mm, EPOXY col gap: 10.47mm, MODEL col gap: 7.25mm
- Strip width measured at 65.36mm (symmetric to 0.03mm)

## Concepts
- automated visual verification
- computer vision measurement
- manufacturing tolerances
- SVG generation

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/card-back-88.9x50.8.svg`
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/card-back-proof-600dpi.png`
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/card-back-preview.html`

_Importance: 5 · Confidence: 1_
