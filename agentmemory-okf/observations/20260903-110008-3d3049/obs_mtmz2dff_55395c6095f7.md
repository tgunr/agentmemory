---
type: CommandRun
title: PIL image crop coordinates computed and cropped region saved
description: Terminal ran Python script to scale coordinates and crop /tmp/mb7.png
resource: agentmemory://observation/obs_mtmz2dff_55395c6095f7
tags: ["Pillow/PIL image processing", "image cropping and resizing", "coordinate scaling", "commandrun"]
timestamp: 2026-09-04T13:10:50.998793+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A Python script using Pillow opened /tmp/mb7.png, derived a scaling factor from the image width relative to 5120 pixels, mapped source coordinates 4496 and 4534 to 1686 and 1700, cropped a 24-pixel-tall strip around that range with margins, upscaled it 10×, and wrote the result to /tmp/mb7_exact.png. The coordinates were printed to stdout and the command completed successfully.

## Facts
- Opened image /tmp/mb7.png with PIL; computed scale = width / 5120.0
- Calculated x0 = int(4496 * scale) = 1686 and x1 = int((4496 + 38) * scale) = 1700; printed "1686 1700"
- Cropped region (1681, 0, 1705, 24) with 5-pixel horizontal margins, resized 10x, saved to /tmp/mb7_exact.png
- Command exited with code 0 and no error output

## Concepts
- Pillow/PIL image processing
- image cropping and resizing
- coordinate scaling

## Files
- `/tmp/mb7.png`
- `/tmp/mb7_exact.png`

_Importance: 3 · Confidence: 1_
