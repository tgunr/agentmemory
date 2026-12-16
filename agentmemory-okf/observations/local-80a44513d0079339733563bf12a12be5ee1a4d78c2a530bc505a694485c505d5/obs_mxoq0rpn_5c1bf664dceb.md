---
type: CommandRun
title: Run offline_check.py
description: Executing offline quality check on image thumbnails
resource: agentmemory://observation/obs_mxoq0rpn_5c1bf664dceb
tags: ["image quality metrics", "offline validation", "thumbnail analysis", "commandrun"]
timestamp: 2026-12-15T13:12:01.355818+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 4
confidence: 1
---
# Summary

The user ran an offline check script to evaluate image processing metrics for various panels. The output provides statistical data on lighting (lit>=40) and ground/art composition for specific thumbnail files.

## Facts
- Command: python3 offline_check.py
- Output includes metrics for Flow.png.png, monsterypodkladki.dxf.png, and monsterypodkladki Rounded Rect.svg.png
- Metrics include: grounds, gain, src mean/min/max, gold lit>=40 share, and ground/art share/med

## Concepts
- image quality metrics
- offline validation
- thumbnail analysis

## Files
- `offline_check.py`
- `panels/thumbs/Flow/Flow.png.png`
- `panels/thumbs/MonsteryPodkladki/monsterypodkladki.dxf.png`
- `panels/thumbs/MonsteryPodkladki/monsterypodkladki Rounded Rect.svg.png`

_Importance: 4 · Confidence: 1_
