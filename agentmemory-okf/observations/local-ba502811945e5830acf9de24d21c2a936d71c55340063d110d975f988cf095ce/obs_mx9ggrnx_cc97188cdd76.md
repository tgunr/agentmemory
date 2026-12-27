---
type: CommandRun
title: Inlay-pocket mismatch reproduced on design e101
description: browser_exec debug test via JavaScript in session carlton-flat-live
resource: agentmemory://observation/obs_mx9ggrnx_cc97188cdd76
tags: ["browser automation", "inlay pocket mismatch", "JavaScript evaluation", "canvas image analysis", "region depth labeling", "commandrun"]
timestamp: 2026-12-04T20:47:58.989631+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A browser_exec JavaScript test reproduced the inlay-pocket mismatch by clicking the random grid style, extracting the findInlayRegions function from page scripts, and comparing colored pixel counts between backing depth regions and actual pocket depth regions on design e101. The result shows the backing is almost entirely colored (88717/88718) while pockets have zero colored pixels (0/30784), confirming the defect with passed=False. This matters because it validates the reported inlay preview bug where pockets are not being rendered despite the backing appearing correct.

## Facts
- Tool: browser_exec, duration 7552ms, status ok, no error
- Design: e101, status: Approximate inlay preview, passed: False
- Backing regions: 88718 total, 88717 colored
- Actual pockets: 30784 total, 0 colored
- Mismatch confirmed: backing is nearly fully colored but pockets have zero colored pixels
- JavaScript extracted findInlayRegions and render functions from page scripts, analyzed canvas pixel data by depth label
- Session: carlton-flat-live, task/workspace under /Users/davec/.hermes/cache/browser-use/workspace/

## Concepts
- browser automation
- inlay pocket mismatch
- JavaScript evaluation
- canvas image analysis
- region depth labeling

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 5 · Confidence: 1_
