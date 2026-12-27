---
type: CommandRun
title: Browser test of Floral design page: solid colors, natural obstacles, clipped fallback
description: Executed browser_exec against http://127.0.0.1:18754/Floral.html via session carlton-flat-stage
resource: agentmemory://observation/obs_mx9fm13n_a81c3659fb40
tags: ["inlay preview", "grid-style switching", "palette validation", "commandrun"]
timestamp: 2026-12-04T20:24:04.883248+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 4
confidence: 1
---
# Summary

Automated browser verification of the Floral design page's inlay preview behavior. The natural-obstacles case produced an approximate inlay preview using 12 on-palette flat colors with zero off-palette pixels and zero black-channel changes, while the clipped fallback case correctly fell back to showing the original image with the "inlay areas unclear" status.

## Facts
- Natural-obstacles test: 13244 red sample pixels, 12 flat colors, 0 off-palette, 0 blackChanged; status "Approximate inlay preview"
- Palette colors observed: #8000ff, #ff0000, #0080ff, #a0522d, #80ff00, #c0c0c0, #00c080, #ff8000, #ff00ff, #0000ff, #00ffff, #ffffff
- Clipped-fallback test: status "Original shown — inlay areas unclear", originalShown true
- Both grid-style switches (solid → random, original → random) completed without errors

## Concepts
- inlay preview
- grid-style switching
- palette validation

## Files
- `http://127.0.0.1:18754/Floral.html`

_Importance: 4 · Confidence: 1_
