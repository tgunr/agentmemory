---
type: CommandRun
title: Browser regression test: black design over colored inlay
description: carlton-stage-regression session, Floral.html via CDP
resource: agentmemory://observation/obs_mx9c7ffz_ec4cbe941a1a
tags: ["browser automation", "CDP (Chrome DevTools Protocol)", "canvas pixel sampling", "regression testing", "grid-style switching", "commandrun"]
timestamp: 2026-12-04T18:48:44.783173+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Executed a browser automation script via CDP to verify black design rendering over colored inlays under solid and random grid styles. The test used canvas pixel sampling to confirm design pixels are black [0,0,0] in both modes, while inlay colors differ (red for solid, cyan/gold for random). Both modes report "Approximate inlay preview" status, indicating the regression check completed successfully without errors.

## Facts
- Tool: browser_exec, session: carlton-stage-regression, duration: 14216ms, status: ok, no error
- Tested black design over colored inlay on http://127.0.0.1:18753/Floral.html using canvas pixel sampling
- Solid grid style: exterior [32,32,32,255], inlay [255,0,0,255] red, design [0,0,0,255] black, status: Approximate inlay preview
- Random grid style: inlay [0,255,255,255] cyan, nestedInlay [255,215,0,255] gold, design [0,0,0,255] black, status: Approximate inlay preview
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce

## Concepts
- browser automation
- CDP (Chrome DevTools Protocol)
- canvas pixel sampling
- regression testing
- grid-style switching

## Files
- `http://127.0.0.1:18753/Floral.html`
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 5 · Confidence: 1_
