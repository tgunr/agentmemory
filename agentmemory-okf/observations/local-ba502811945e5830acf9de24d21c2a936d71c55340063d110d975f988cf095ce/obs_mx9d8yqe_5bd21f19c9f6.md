---
type: CommandRun
title: Browser regression test on carltoncrafted.com
description: Session: carlton-stage-regression
resource: agentmemory://observation/obs_mx9d8yqe_5bd21f19c9f6
tags: ["browser automation", "visual regression testing", "canvas pixel analysis", "Chrome DevTools Protocol (CDP)", "commandrun"]
timestamp: 2026-12-04T19:17:56.054328+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Executed a browser automation script via CDP on carltoncrafted.com to compare solid, random, and gold grid-style preview outputs. The script clicked grid-style radio buttons, rendered design thumbnails to canvas, and analyzed pixel data to detect regression. Random style produced uniform yellow inlay pixels; gold style showed expected ink coverage and red-channel distributions across four floral design targets.

## Facts
- Tool: browser_exec, duration 23837ms, status ok, no error
- Task ID: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
- Tool call ID: call_wUjVVWa68XvYWTBd1FRw6UME
- Target URL: https://carltoncrafted.com/designs/?cat=Floral
- Random grid regression: 164535 inlay pixels, 1 distinct color (yellow 255,255,0)
- Gold grid regression measured 4 targets: /Part1/Dxf/1.dxf.png (49664 ink px), /Part1/Dxf/12.dxf.png (25009 ink px), /Part1/Dxf/13.dxf.png (62108 ink px), /Lotus_Flower/loto.svg.png (46955 ink px)
- All gold targets status: 'Gold preview'; red channel percentiles around P10=72-100, P50=160-163, P90=173-209, Max=212
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce

## Concepts
- browser automation
- visual regression testing
- canvas pixel analysis
- Chrome DevTools Protocol (CDP)

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 5 · Confidence: 1_
