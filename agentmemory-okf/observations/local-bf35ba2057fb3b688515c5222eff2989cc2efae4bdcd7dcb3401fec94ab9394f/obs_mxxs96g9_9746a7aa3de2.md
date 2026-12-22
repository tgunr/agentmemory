---
type: CommandRun
title: ImageMagick annotation fails due to missing Helvetica-Bold font
description: Terminal command exited with code 1 while processing win2.png
resource: agentmemory://observation/obs_mxxs96g9_9746a7aa3de2
tags: ["ImageMagick", "font rendering", "annotate", "ImageMagick font missing", "commandrun"]
timestamp: 2026-12-21T21:24:28.521879+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to composite an image using ImageMagick, but failed when ImageMagick could not locate the Helvetica-Bold font required for the annotate operation. The error occurred during the magick annotate step, preventing the subsequent sips dimension query from running.

## Facts
- Working directory: /Users/davec/.hermes/profiles/develop/cache/scratch
- ImageMagick error: unable to read font `Helvetica-Bold' @ error/annotate.c/RenderFreetype/1695
- Exit code: 1, status: error
- Command chain: magick crop ss3.png to win2.png, then draw roundrectangle and annotate "Freefall" into freefall_pane.png, then sips dimension query
- sips never executed because the magick annotate step failed

## Concepts
- ImageMagick
- font rendering
- annotate
- ImageMagick font missing

## Files
- `/Users/davec/.hermes/profiles/develop/cache/scratch/ss3.png`
- `/Users/davec/.hermes/profiles/develop/cache/scratch/win2.png`
- `/Users/davec/.hermes/profiles/develop/cache/scratch/freefall_pane.png`

_Importance: 4 · Confidence: 1_
