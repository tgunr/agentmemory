---
type: CommandRun
title: Capture gold preview baseline hash via browser
description: browser_exec on carlton-flat-live session
resource: agentmemory://observation/obs_mx9fmnoi_e3261dc861e4
tags: ["visual regression baseline", "canvas image hashing", "browser automation", "commandrun"]
timestamp: 2026-12-04T20:24:34.146367+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 4
confidence: 1
---
# Summary

Executed a browser script to bring the page to front, select the gold grid style, wait for render, then hash the resulting preview image canvas. Captured a baseline hash of 1224160503 at 400x786 resolution with status "Gold preview" for later comparison.

## Facts
- Clicked input[name=grid-style][value=gold] and waited 7 seconds for render
- Computed FNV-style hash of preview image canvas: 1224160503
- Preview image dimensions: 400x786
- Preview status text: "Gold preview"
- Session: carlton-flat-live; exit code 0; no error

## Concepts
- visual regression baseline
- canvas image hashing
- browser automation

_Importance: 4 · Confidence: 1_
