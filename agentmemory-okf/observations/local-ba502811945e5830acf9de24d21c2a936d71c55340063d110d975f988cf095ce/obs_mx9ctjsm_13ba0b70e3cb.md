---
type: CommandRun
title: Color controls accessibility and mobile visibility verified
description: browser_exec via CDP on carlton-stage-regression session
resource: agentmemory://observation/obs_mx9ctjsm_13ba0b70e3cb
tags: ["accessibility testing", "AX tree", "color controls", "mobile viewport emulation", "CDP", "regression testing", "commandrun"]
timestamp: 2026-12-04T19:05:56.854254+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A browser automation script checked color radio controls for keyboard and screen reader accessibility using the Chrome DevTools Protocol. It confirmed all 16 color options are exposed as visible accessible radios and remain fully visible within a 320x568 mobile viewport with no horizontal overflow. The selected color in the grid is White.

## Facts
- 16 visible accessible radio buttons found in the accessibility tree
- 16 distinct color names verified: Blue, Brown, Cyan, Gold, Green, Lime, Magenta, Mint, Orange, Pink, Red, Silver, Sky blue, Violet, White, Yellow
- Mobile viewport emulated at 320x568 with deviceScaleFactor 1
- All 16 color options visible within mobile viewport; body width 320px matches viewport width
- Currently selected color is White
- Tool output status: ok, no errors

## Concepts
- accessibility testing
- AX tree
- color controls
- mobile viewport emulation
- CDP
- regression testing

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 5 · Confidence: 1_
