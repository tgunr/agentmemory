---
type: file_edit
title: Per-row font sizing in card back builder
description: build_card_back.py loop now accepts varying sizes per row
resource: agentmemory://observation/obs_mwngo0qs_81abb0128811
tags: ["Python zip iteration", "PIL ImageFont truetype", "card back generation", "file_edit"]
timestamp: 2026-11-19T11:22:41.472795+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 5
confidence: 1
---
# Summary

A patch edited the text-drawing loop in build_card_back.py so each row can use its own font size from a sizes list, replacing the previous fixed EXAMPLE_PT size. The change affects how example text is rendered on marketing card backs. Lint validation passed successfully.

## Facts
- Modified /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py
- Changed loop to zip ROWS, ROW_Y, and sizes together, unpacking (label, ex), y, s
- Font size now uses per-row value s instead of fixed EXAMPLE_PT constant
- Lint validation passed with status ok

## Concepts
- Python zip iteration
- PIL ImageFont truetype
- card back generation

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py`

_Importance: 5 · Confidence: 1_
