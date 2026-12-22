---
type: FileRead
title: Read build_card_back.py for laser-engraved business card
description: Script for xTool P3 IR laser engraving on anodized aluminum
resource: agentmemory://observation/obs_mwngqpje_435fdf0b35f4
tags: ["laser engraving", "vector text generation", "Python PIL imaging", "anodized aluminum business card", "xTool P3", "fileread"]
timestamp: 2026-11-19T11:24:46.914678+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 4
confidence: 1
---
# Summary

Read the first 40 lines of build_card_back.py, a Python script that generates vector artwork for engraving the back of a black anodized aluminum business card using an xTool P3 IR laser. The script defines card geometry, typography constants, and service description rows (CNC woodworking, laser cutting, epoxy inlay, model to part) for layout on the card. The file is truncated at line 40 of 188, so the rendering/save logic remains unread.

## Facts
- File path: /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py
- File size: 8332 bytes, 188 total lines; only lines 1-40 shown (truncated)
- Target machine: xTool P3 + 5W IR (1064nm, 4ns pulsed) module for black anodized aluminum
- Card dimensions: 88.9 x 50.8 mm with 3.175 mm corner radius
- Output is vector text only using PIL (Image, ImageDraw, ImageFont)
- Defines four service rows and a strip line for engraving layout
- Fonts loaded from /System/Library/Fonts/Supplemental (Arial.ttf, Arial Bold.ttf)

## Concepts
- laser engraving
- vector text generation
- Python PIL imaging
- anodized aluminum business card
- xTool P3

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/build_card_back.py`

_Importance: 4 · Confidence: 1_
