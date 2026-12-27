---
type: CommandRun
title: Single inlay preservation regression test passed
description: browser_exec on carlton-stage-regression session
resource: agentmemory://observation/obs_mx9a0etl_0b17b4c9fb00
tags: ["regression test", "inlay preview", "canvas pixel sampling", "commandrun"]
timestamp: 2026-12-04T17:47:18.153094+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A regression test verified that single inlays are preserved in the Floral-black page preview. The script drew a circle on a canvas, set it as the design thumbnail, switched to solid grid style, then sampled pixels from the rendered preview. The inlay pixel came back red while background and outline remained black, confirming the inlay survived rendering.

## Facts
- Tool: browser_exec, session "carlton-stage-regression", duration 4836ms, exit_code 0, no error
- Tested page: http://127.0.0.1:18753/Floral-black.html
- Preview status reported: "Approximate inlay preview"
- Pixel samples: background [0,0,0,255] (black), outline [0,0,0,255] (black), inlay [255,0,0,255] (red)
- Single circle inlay was preserved and rendered red while background/outline stayed black

## Concepts
- regression test
- inlay preview
- canvas pixel sampling

## Files
- `http://127.0.0.1:18753/Floral-black.html`

_Importance: 5 · Confidence: 1_
