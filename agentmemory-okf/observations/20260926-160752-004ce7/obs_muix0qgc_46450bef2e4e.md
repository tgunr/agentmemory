---
type: file_edit
title: Adjusted DXF outline adjacency threshold in dxf-colorize
description: Tuned proximity threshold for detecting visually contacting outlines
resource: agentmemory://observation/obs_muix0qgc_46450bef2e4e
tags: ["DXF colorization", "outline adjacency threshold", "geometric proximity detection", "file_edit"]
timestamp: 2026-09-26T21:42:12.968927+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 4
confidence: 1
---
# Summary

A patch reduced the outline-adjacency threshold in dxf-colorize from 1.2% to 0.6% of drawing extent, making adjacency detection more selective for visually contacting outlines. This affects the script's geometry logic used during DXF colorization.

## Facts
- Modified /Users/davec/usr/bin/dxf-colorize
- Changed the comment to describe adjacency as outlines closer than about 0.6% of drawing size for visual contact
- Changed the adjacency threshold from 0.012 * extent to 0.006 * extent
- extent is calculated as the maximum horizontal or vertical span of the item points

## Concepts
- DXF colorization
- outline adjacency threshold
- geometric proximity detection

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 4 · Confidence: 1_
