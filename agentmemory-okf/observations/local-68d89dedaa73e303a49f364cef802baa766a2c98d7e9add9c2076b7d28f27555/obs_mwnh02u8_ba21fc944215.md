---
type: file_edit
title: Add XML declaration removal to card back SVG builder
description: build_card_back.py
resource: agentmemory://observation/obs_mwnh02u8_ba21fc944215
tags: ["SVG processing", "XML declaration stripping", "Python string replacement", "file_edit"]
timestamp: 2026-11-19T11:32:04.060138+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 5
confidence: 1
---
# Summary

A patch modified build_card_back.py to remove the XML declaration (<?xml ...?>) from SVG file contents before further processing. This runs for both scale variants (1.0x actual size and 2.2x detail) to ensure clean SVG output without the header line.

## Facts
- Inserted body.replace('<?xml version="1.0" encoding="UTF-8"?>\n', '') to strip the XML header from SVG content
- Change applied inside the for scale, name loop at line 178 of build_card_back.py
- Affected file: /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py
- Patch succeeded with lint status ok

## Concepts
- SVG processing
- XML declaration stripping
- Python string replacement

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py`

_Importance: 5 · Confidence: 1_
