---
type: CommandRun
title: Cropped and upscaled screenshot region with PIL
description: Terminal python3 command processing a BTT screenshot
resource: agentmemory://observation/obs_mtmzhhnz_628ca377ff8b
tags: ["Pillow / PIL image processing", "screenshot cropping and upscaling", "screen coordinate scaling", "commandrun"]
timestamp: 2026-09-04T13:22:36.330998+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A Python one-liner used Pillow to load a BTT screenshot, calculate a scale factor from the image width, crop a narrow horizontal strip around coordinates 1663-1697, upscale it 10x, and write the result to /tmp/final_crop2.png. This appears to be inspecting or magnifying a small UI element from the screen capture.

## Facts
- Opened screenshot at /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788528087499.png using Pillow
- Computed scale = image_width / 5120.0 and cropped region x0=1663 to x1=1697, full height 26
- Resized crop 10x and saved to /tmp/final_crop2.png
- Command exit code 0, printed output "1663 1697"

## Concepts
- Pillow / PIL image processing
- screenshot cropping and upscaling
- screen coordinate scaling

## Files
- `/tmp/final_crop2.png`
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/BTTScreenshots/screenshot_screen_0_1788528087499.png`

_Importance: 4 · Confidence: 1_
