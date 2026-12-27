---
type: Observation
title: Hermes vision capture reveals SSH error and gateway UI state
description: Hermes desktop app, 1456x1137 vision mode screenshot
resource: agentmemory://observation/obs_mtdaav01_29d88b187a48
tags: ["SSH connection", "gateway selection", "UI debugging", "Hermes desktop app", "vision capture", "observation"]
timestamp: 2026-08-28T18:27:41.039115+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A vision-mode capture of the Hermes desktop application revealed an SSH connection failure to pro.local port 22 while displaying gateway switching UI context. The interface shows an index.tsx modification of +10/-4 lines and a bottom input prompt reading "still no gateway selection," indicating active debugging of gateway functionality. The screenshot was saved to the Hermes cache for auxiliary vision analysis.

## Facts
- SSH error: Could not connect to pro via davec@pro.local port 22 (No route to host)
- Gateway selector displays "This device" with active session "Show gateway switching on mini.local"
- Main content references bordered-chip class, rollback command, and /Applications/Hermes.app/Contents/Resources/
- File change summary: index.tsx +10 -4 lines (1 file changed)
- Bottom input field contains prompt "still no gateway selection"
- Screenshot cached at /Users/davec/.hermes/cache/images/computer_use_d467e282f0bf468f9efb3286064cea13.png

## Concepts
- SSH connection
- gateway selection
- UI debugging
- Hermes desktop app
- vision capture

## Files
- `/Users/davec/.hermes/cache/images/computer_use_d467e282f0bf468f9efb3286064cea13.png`
- `/Applications/Hermes.app/Contents/Resources/`

_Importance: 4 · Confidence: 1_
