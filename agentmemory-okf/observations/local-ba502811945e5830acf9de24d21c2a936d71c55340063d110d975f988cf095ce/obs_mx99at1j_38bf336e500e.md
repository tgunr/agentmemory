---
type: CommandRun
title: browser_exec: Carlton Crafted preview mode regression test
description: Session carlton-prod-regression, 21.5s, status ok
resource: agentmemory://observation/obs_mx99at1j_38bf336e500e
tags: ["browser automation", "CDP (Chrome DevTools Protocol)", "regression testing", "canvas pixel analysis", "preview modes", "commandrun"]
timestamp: 2026-12-04T17:27:23.527577+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Ran a browser automation script against the live Carlton Crafted floral designs page to regression-test preview mode switching (gold/solid/random), canvas-based color verification, dialog state, and mobile viewport control visibility. The session completed successfully with no JavaScript errors captured.

## Facts
- Tool: browser_exec with CDP and JS execution on https://carltoncrafted.com/designs/?cat=Floral
- Tested grid-style preview modes: gold, solid (#ff0000 inlay color), and random
- Used canvas pixel analysis to verify gold median red channel and solid red pixel percentage
- Verified dialog preview-mode controls remain visible within a 320x568 mobile viewport emulation
- Collected window.__errors throughout; status ok, error_message null, duration_ms 21488

## Concepts
- browser automation
- CDP (Chrome DevTools Protocol)
- regression testing
- canvas pixel analysis
- preview modes

## Files
- `https://carltoncrafted.com/designs/?cat=Floral`

_Importance: 5 · Confidence: 1_
