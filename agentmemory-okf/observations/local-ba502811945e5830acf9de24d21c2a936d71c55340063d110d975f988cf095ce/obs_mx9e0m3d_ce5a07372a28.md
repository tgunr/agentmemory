---
type: CommandRun
title: Browser JS pixel-level preview check returns Gold preview status
description: browser_exec session carlton-stage-regression
resource: agentmemory://observation/obs_mx9e0m3d_ce5a07372a28
tags: ["browser automation", "pixel-level image comparison", "preview status regression", "commandrun"]
timestamp: 2026-12-04T19:39:26.041027+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 4
confidence: 1
---
# Summary

JavaScript was executed in the browser to compare source image pixels against a thumbnail preview. It computed an FNV-style hash, median brightness of non-transparent pixels, and read the preview status element. The result confirms a 'Gold preview' at the local Floral page, useful for regression testing of image preview generation.

## Facts
- Tool: browser_exec, duration 343ms, exit code 0, success true
- Session: carlton-stage-regression
- Target thumbnail: /panels/thumbs/Floral/Part1/Dxf/1.dxf.png
- Computed hash: 1231128899, median brightness: 225, non-transparent pixels n: 49664
- Preview status text: 'Gold preview'
- Page URL: http://127.0.0.1:18753/Floral.html

## Concepts
- browser automation
- pixel-level image comparison
- preview status regression

## Files
- `/panels/thumbs/Floral/Part1/Dxf/1.dxf.png`

_Importance: 4 · Confidence: 1_
