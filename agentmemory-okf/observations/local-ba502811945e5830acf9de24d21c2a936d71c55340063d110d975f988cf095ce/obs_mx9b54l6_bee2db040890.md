---
type: CommandRun
title: Browser pixel analysis of four inlay preview images
description: Session carlton-stage-regression on local browser page Floral-black.html
resource: agentmemory://observation/obs_mx9b54l6_bee2db040890
tags: ["browser automation", "Chrome DevTools Protocol", "canvas pixel analysis", "inlay masks", "preview validation", "commandrun"]
timestamp: 2026-12-04T18:18:57.786932+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 4
confidence: 1
---
# Summary

The browser executed a canvas-based pixel scan of four inlay preview images to compare their red/black masks. All images loaded as approximate inlay previews, and the counts give a baseline for verifying whether rendered inlays match expected masks.

## Facts
- Opened http://127.0.0.1:18753/Floral-black.html and activated grid style solid.
- Checked four thumbnails: /Part1/Dxf/1.dxf.png, /Part1/Dxf/12.dxf.png, /Part1/Dxf/13.dxf.png, /Floral/13.dxf.png.
- All four reported status "Approximate inlay preview" with images loaded.
- Pixel counts: 1.dxf.png red=77688, black=217099, total=314400; 12.dxf.png red=153474, black=151129, total=314400; 13.dxf.png red=72375, black=221658, total=314400; Floral/13.dxf.png red=54188, black=308084, total=373200.
- nonRed was 0 for every image, meaning only pure red and pure black pixels were detected.

## Concepts
- browser automation
- Chrome DevTools Protocol
- canvas pixel analysis
- inlay masks
- preview validation

## Files
- `http://127.0.0.1:18753/Floral-black.html`

_Importance: 4 · Confidence: 1_
