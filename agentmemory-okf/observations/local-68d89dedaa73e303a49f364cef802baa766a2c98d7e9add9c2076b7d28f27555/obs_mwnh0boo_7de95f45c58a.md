---
type: CommandRun
title: Build card back assets and generate previews
description: Running build script and image processing via Python heredoc
resource: agentmemory://observation/obs_mwnh0boo_7de95f45c58a
tags: ["image processing", "print production", "SVG generation", "Pillow (PIL)", "commandrun"]
timestamp: 2026-11-19T11:32:15.522990+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 5
confidence: 1
---
# Summary

The build process for the card back assets was executed, producing SVG and high-resolution PNG files. A Python script was used to downsample the proof and create a zoomed-in detail crop to verify print legibility. The command exited with code 1, though output was still produced.

## Facts
- Generated card-back-88.9x50.8.svg
- Generated card-back-proof-600dpi.png (2100x1200 px)
- Generated card-back-preview.html, which contains 0 XML version declarations
- Python script created card-back-proof-view.png and card-back-detail.png for legibility checks

## Concepts
- image processing
- print production
- SVG generation
- Pillow (PIL)

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py`
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/card-back-88.9x50.8.svg`
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/card-back-proof-600dpi.png`
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/card-back-preview.html`
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/card-back-proof-view.png`
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/card-back-detail.png`

_Importance: 5 · Confidence: 1_
