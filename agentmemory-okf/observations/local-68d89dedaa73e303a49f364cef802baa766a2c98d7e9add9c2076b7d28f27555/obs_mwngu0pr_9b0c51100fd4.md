---
type: CommandRun
title: Built card back artwork via build_card_back.py
description: Ran in CTC/Marketing/card-back directory; cleaned old artifacts then regenerated SVG, PNG proof, and HTML preview
resource: agentmemory://observation/obs_mwngu0pr_9b0c51100fd4
tags: ["build script", "SVG generation", "PNG rendering", "label layout calculation", "card back artwork", "commandrun"]
timestamp: 2026-11-19T11:27:21.372277+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 4
confidence: 1
---
# Summary

The terminal ran build_card_back.py after deleting stale output files, successfully regenerating the card back SVG, a 600 DPI proof PNG, and an HTML preview. The script output shows label width calculations for four manufacturing processes and confirms all artifacts were written. This is a routine artwork build step for the card-back marketing material.

## Facts
- Working directory: /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back
- Removed existing card-back-88.9x50.8.svg, card-back-proof-600dpi.png, and card-back-preview.html before rebuild
- Script reported strip usable: 79.90 mm; strip width: 64.99 mm; example column width available: 55.40 mm; used example sizes: [6.2, 6.2, 6.2, 6.2]
- Label layouts computed: CNC WOODWORKING (21.98 mm), LASER CUTTING (17.24 mm), EPOXY INLAY (14.31 mm), MODEL TO PART (17.51 mm)
- Wrote card-back-88.9x50.8.svg (4914 bytes), card-back-proof-600dpi.png (2100x1200 px, 85587 bytes), card-back-preview.html (10570 bytes)
- Exit code 0; all three output files present in directory listing

## Concepts
- build script
- SVG generation
- PNG rendering
- label layout calculation
- card back artwork

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py`
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/card-back-88.9x50.8.svg`
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/card-back-proof-600dpi.png`
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/card-back-preview.html`

_Importance: 4 · Confidence: 1_
