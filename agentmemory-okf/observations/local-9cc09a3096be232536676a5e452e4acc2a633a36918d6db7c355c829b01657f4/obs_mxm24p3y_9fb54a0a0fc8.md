---
type: CommandRun
title: Mobile layout check via 390px iframe
description: Browser exec injected JS to measure epoxy grid section on mobile viewport
resource: agentmemory://observation/obs_mxm24p3y_9fb54a0a0fc8
tags: ["mobile responsive testing", "iframe viewport injection", "CSS grid measurement", "commandrun"]
timestamp: 2026-12-13T16:27:41.470341+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

Injected JavaScript into a browser page to create a 390px-wide iframe loading /index.php?mobtest=2, then measured the epoxy section's position, height, grid column width, product card count, and document width. Captured a full-page screenshot saved to /tmp/atomm/mobile2.jpg. The mobile grid shows a single 339px column with 9 cards across a 375px document width.

## Facts
- iframe created at 390px width, full viewport height, loaded /index.php?mobtest=2
- Measured results: epoxyTop 5022, epoxyH 1214, gridCols "339px", cards 9, docW 375
- Screenshot captured at 80% JPEG quality and saved to /tmp/atomm/mobile2.jpg
- Task ID: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
- Execution duration 2958 ms, status ok, exit code 0

## Concepts
- mobile responsive testing
- iframe viewport injection
- CSS grid measurement

## Files
- `/tmp/atomm/mobile2.jpg`

_Importance: 5 · Confidence: 1_
