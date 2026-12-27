---
type: CommandRun
title: Black panel colored inlay region test (solid vs random grid styles)
description: Browser regression test on Floral-black.html using synthetic 100x100 panel
resource: agentmemory://observation/obs_mx99y87i_ec7ddd792bba
tags: ["inlay coloring", "grid style rendering", "browser regression test", "canvas pixel sampling", "commandrun"]
timestamp: 2026-12-04T17:45:36.270320+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A synthetic black-panel design was injected into Floral-black.html and rendered under two grid styles. Under 'solid', both inlay regions rendered red; under 'random', the two inlays rendered distinct colors (orange and blue). This confirms the inlay coloring logic differentiates regions per grid style and that the black backing/outline pixels remain unchanged.

## Facts
- Page tested: http://127.0.0.1:18753/Floral-black.html
- Synthetic panel: white 100x100 canvas, black 2px outline at (4,4,92,92), two inlay regions at (20,20,20,20) and (60,60,20,20)
- Solid grid style: status 'Approximate inlay preview'; outside/backing/outline pixels all black [0,0,0,255]; firstInlay and secondInlay both red [255,0,0,255]
- Random grid style: status 'Approximate inlay preview'; backing/outline pixels black [0,0,0,255]; firstInlay orange [255,128,0,255]; secondInlay blue [0,0,255,255]
- Test succeeded with exit code 0, no errors

## Concepts
- inlay coloring
- grid style rendering
- browser regression test
- canvas pixel sampling

## Files
- `Floral-black.html`

_Importance: 5 · Confidence: 1_
