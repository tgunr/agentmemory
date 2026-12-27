---
type: CommandRun
title: Browser regression check: Lotus Flower design shows "Original shown — inlay areas unclear"
description: carlton-stage-regression session, preview status inspection
resource: agentmemory://observation/obs_mx9b5nfs_9c694052b5f2
tags: ["regression testing", "SVG preview rendering", "inlay area detection", "ambiguous design handling", "commandrun"]
timestamp: 2026-12-04T18:19:22.216770+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A browser_exec call in the carlton-stage-regression session scrolled to the Lotus Flower design card (loto.svg.png) and, after a 10-second render wait, read its preview status. The status reports "Original shown — inlay areas unclear", indicating the faint SVG design's inlay regions could not be detected and the original (unprocessed) image is being displayed. This is a regression-test observation for ambiguous/faint design handling.

## Facts
- Session name: carlton-stage-regression
- Target design thumbnail: /panels/thumbs/Floral/Lotus_Flower/loto.svg.png
- Preview status text: "Original shown — inlay areas unclear"
- Preview image URL prefix: http://127.0.0.1:18753/pa (truncated at 25 chars)
- Command succeeded (exit_code 0, success true) after ~10.3s runtime
- Waited 10s between scrollIntoView and status read to allow preview render

## Concepts
- regression testing
- SVG preview rendering
- inlay area detection
- ambiguous design handling

## Files
- `/panels/thumbs/Floral/Lotus_Flower/loto.svg.png`

_Importance: 5 · Confidence: 1_
