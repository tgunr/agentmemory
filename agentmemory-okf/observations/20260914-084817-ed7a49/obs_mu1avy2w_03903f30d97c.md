---
type: CommandRun
title: OCR probe images with Tesseract
description: Ran Tesseract OCR on barn probe PNG screenshots
resource: agentmemory://observation/obs_mu1avy2w_03903f30d97c
tags: ["OCR", "Tesseract", "image preprocessing", "commandrun"]
timestamp: 2026-09-14T13:50:33.029837+00:00
source: agentmemory
session_id: 20260914_084817_ed7a49
importance: 3
confidence: 1
---
# Summary

Tesseract OCR was run on five barn probe screenshot PNGs but returned empty text for all of them. This suggests either the images contain no recognizable text, are too low resolution, or need preprocessing before OCR can extract content.

## Facts
- Command processed 5 PNG files: /tmp/barn_probe_480_60_0_0.png, /tmp/barn_probe_480_60_0_1020.png, /tmp/barn_probe_480_60_1440_0.png, /tmp/barn_probe_480_60_1440_1020.png, /tmp/barn_probe_600_80_660_500.png
- Tesseract produced no text output for any of the 5 images
- Exit code was 0, no error reported

## Concepts
- OCR
- Tesseract
- image preprocessing

## Files
- `/tmp/barn_probe_480_60_0_0.png`
- `/tmp/barn_probe_480_60_0_1020.png`
- `/tmp/barn_probe_480_60_1440_0.png`
- `/tmp/barn_probe_480_60_1440_1020.png`
- `/tmp/barn_probe_600_80_660_500.png`

_Importance: 3 · Confidence: 1_
