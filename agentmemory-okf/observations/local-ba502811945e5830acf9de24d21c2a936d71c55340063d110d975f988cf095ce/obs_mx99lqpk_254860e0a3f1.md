---
type: CommandRun
title: SSH grep retrieves render() image-processing function from remote PHP file
description: Ran grep -A100 on /alpha/sites/cc/designs/index.php via SSH to 10.1.2.1
resource: agentmemory://observation/obs_mx99lqpk_254860e0a3f1
tags: ["image processing", "canvas pixel manipulation", "flood fill / connected components", "LUT color mapping", "monochrome validation", "commandrun"]
timestamp: 2026-12-04T17:35:53.720077+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 4
confidence: 1
---
# Summary

A terminal SSH command extracted the render() JavaScript function embedded in a PHP design file on host 10.1.2.1. The function rasterizes an image onto a canvas, validates it is monochrome and within size limits, optionally boosts faint linework contrast, detects enclosed pixel regions via flood fill for solid/random styles, and applies a gold LUT color mapping. This matters because it reveals the core image-preview algorithm used for design rendering.

## Facts
- Command: ssh root@10.1.2.1 'grep -n -A100 "function render(source" /alpha/sites/cc/designs/index.php'
- Function render(source, style, choice) starts at line 313 of index.php
- Rejects images with n > 4,000,000 pixels or non-monochrome content (bad > max(10, n*0.001))
- Applies gold gain up to 3.5x for faint low-contrast linework when inkPixels >= 50 and whitePixels/n >= 0.9
- Uses BFS/flood fill to detect enclosed regions for style === 'solid' or 'random'; throws if no regions found
- Maps pixels to gold colors via goldLut lookup table; otherwise applies sepia-like tone (212, 175, 55)
- Task ID: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce; duration 468ms; no error

## Concepts
- image processing
- canvas pixel manipulation
- flood fill / connected components
- LUT color mapping
- monochrome validation

## Files
- `/alpha/sites/cc/designs/index.php`

_Importance: 4 · Confidence: 1_
