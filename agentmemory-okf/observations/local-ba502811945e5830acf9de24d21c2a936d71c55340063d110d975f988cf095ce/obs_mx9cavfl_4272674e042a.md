---
type: file_edit
title: Updated raster inlay preview generation rules
description: Multiple patch operations to raster-inlay-previews file
resource: agentmemory://observation/obs_mx9cavfl_4272674e042a
tags: ["raster image processing", "flood-fill connectivity", "BFS adjacency graph", "inlay preview polarity convention", "file_edit"]
timestamp: 2026-12-04T18:51:25.473866+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Multiple patches modified the raster-inlay-previews file, changing the core algorithmic rules for generating panel inlay previews. The updates shift from an even-odd material convention to a user-reference-driven polarity, revise flood-fill and BFS connectivity logic, and update synthetic test expectations for black designs on colored inlays.

## Facts
- Four patch operations applied to raster-inlay-previews
- Changed preview convention: black design shapes/linework over colored inlay, not black panel backing with black linework
- Updated flood-fill logic: follow user's reference polarity instead of assuming enclosed components are inlay material
- Revised topology test: color spanning field at distance 2 and nested regions at 6,10…, leave distance 4,8… black for black-design-on-colored-inlay convention
- Updated synthetic test: panel field colored, nested design black, nested inlay colored again; dark-neutral exterior distinguishes black panel edge
- Tool call succeeded with status ok, duration 190ms

## Concepts
- raster image processing
- flood-fill connectivity
- BFS adjacency graph
- inlay preview polarity convention

## Files
- `raster-inlay-previews`

_Importance: 5 · Confidence: 1_
