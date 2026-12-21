---
type: CommandRun
title: PIL ImageDraw on RGBA replaces pixels instead of alpha-compositing
description: Verified that drawing a transparent ellipse punches a real hole in an RGBA image
resource: agentmemory://observation/obs_mshhvjnq_98140146fa5a
tags: ["Pillow / PIL", "RGBA alpha channel", "ImageDraw ellipse", "alpha compositing vs pixel replacement", "transparent hole punch", "commandrun"]
timestamp: 2026-08-06T12:31:05.758291+00:00
source: agentmemory
session_id: 20260806_072921_2e9d20
importance: 5
confidence: 1
---
# Summary

A quick Pillow experiment confirmed that ImageDraw writes pixels directly rather than alpha-compositing onto an RGBA image, so drawing with fill=(0,0,0,0) erases the underlying color entirely and produces a true transparent hole. This is the correct technique for punching holes/masks in sprites, but it means any semi-transparent or blended overlay must be done with Image.alpha_composite or manual pixel math instead of ImageDraw.

## Facts
- Script created a 50x50 RGBA image filled with (255, 0, 0, 255) using Image.new('RGBA', (50, 50), (255, 0, 0, 255))
- Drew draw.ellipse([10,10,30,30], fill=(0,0,0,0)) with Pillow's ImageDraw
- Pixel at (20, 20) inside the hole read back as (0, 0, 0, 0) — fully transparent, no blending with the red background
- Pixel at (5, 5) outside the hole remained (255, 0, 0, 255)
- Command exited with code 0, no errors

## Concepts
- Pillow / PIL
- RGBA alpha channel
- ImageDraw ellipse
- alpha compositing vs pixel replacement
- transparent hole punch

_Importance: 5 · Confidence: 1_
