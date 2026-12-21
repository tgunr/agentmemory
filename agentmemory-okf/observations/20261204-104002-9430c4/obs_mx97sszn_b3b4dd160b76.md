---
type: CommandRun
title: Browser test of SVG preview fallback on Floral designs page
description: Headless Chrome CDP script verifying preview status, JS errors, and form labels
resource: agentmemory://observation/obs_mx97sszn_b3b4dd160b76
tags: ["SVG preview fallback", "browser automation via CDP", "JS error capture in page", "inlay preview", "设计预览降级", "commandrun"]
timestamp: 2026-12-04T16:45:24.035662+00:00
source: agentmemory
session_id: 20261204_104002_9430c4
importance: 5
confidence: 1
---
# Summary

The test confirmed SVG previews gracefully fall back to the original image with the message "Original shown — preview unavailable" for open/non-monochrome lottie-style designs, with zero JS errors. It also verified the preview UI labels and disclaimer copy render correctly.

## Facts
- browser_exec (local, 100s timeout) ran an 8.3s script against https://carltoncrafted.com/designs/?cat=Floral
- Injected window.__errors array via Page.addScriptToEvaluateOnNewDocument capturing 'error' and 'unhandledrejection' events
- Test set #filter value to 'loto' with input event, scrolled #grid into view, set #previewMode to 'random' with change event
- 4 SVG designs matched: 'loto', 'loto 2', 'loto middle', 'lotou outline middle'
- All 4 SVG designs reported status text "Original shown — preview unavailable" with fallback img src from https://carltoncraft
- window.__errors was empty — no console/runtime errors during preview generation
- Preview control labels are "Preview style (entire category)" and "Inlay color"
- #previewNote disclaimer: "Inlay previews are approximate, not manufacturing specifications: only detected enclosed areas are colored. Open, incomplete or non-monochrome designs may remain original; check the design with us before ordering."

## Concepts
- SVG preview fallback
- browser automation via CDP
- JS error capture in page
- inlay preview
- 设计预览降级

## Files
- `https://carltoncrafted.com/designs/?cat=Floral`

_Importance: 5 · Confidence: 1_
