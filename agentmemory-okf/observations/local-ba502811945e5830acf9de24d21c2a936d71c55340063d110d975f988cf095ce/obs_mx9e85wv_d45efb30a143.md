---
type: CommandRun
title: Bright gold regression comparison live vs candidate
description: carlton-stage-regression session, browser_exec
resource: agentmemory://observation/obs_mx9e85wv_d45efb30a143
tags: ["visual regression testing", "bright gold preview", "pixel brightness analysis", "browser automation regression", "commandrun"]
timestamp: 2026-12-04T19:45:18.319216+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 6
confidence: 1
---
# Summary

Ran a browser automation script that loaded the live Carlton site and a local candidate, selected gold grid style, and measured red channel brightness percentiles (P50/P90) and lit pixel counts on four representative design images. The candidate consistently renders brighter, more intense gold than live across all targets, indicating a visual regression in the bright gold display that requires investigation.

## Facts
- Compared 4 design thumbnails across live (carltoncrafted.com/designs/?cat=Floral) and candidate (http://127.0.0.1:18753/Floral.html) with grid-style gold selected
- Live redP50 values: 68, 65, 68, 34; redP90: 116, 111, 121, 77; lit: 7475, 4016, 8778, 6411
- Candidate redP50 values: 131, 117, 137, 74; redP90: 198, 193, 202, 158; lit: 10288, 5750, 11770, 11148
- All candidate targets show significantly higher red brightness and lit pixel counts than live, with all statuses reading 'Gold preview'
- Tool execution duration: 25382 ms, status ok, exit code 0
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce

## Concepts
- visual regression testing
- bright gold preview
- pixel brightness analysis
- browser automation regression

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 6 · Confidence: 1_
