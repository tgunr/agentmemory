---
type: FileRead
title: Read diagnostic browser algorithm script for inlay image analysis
description: Investigating source-compatible typed-array geometry in /Users/davec/.hermes/cache/scratch/inlay_investigation/browser_algorithm.cjs
resource: agentmemory://observation/obs_mx9avds9_517bb84667a7
tags: ["typed-array image analysis", "connected components labeling", "BFS distance transform", "4-connected and 8-connected flood fill", "background region detection", "Node.js diagnostic script", "fileread"]
timestamp: 2026-12-04T18:11:23.145517+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 4
confidence: 1
---
# Summary

The script analyzes a grayscale image as typed arrays to segment light and ink regions, label connected components, and compute BFS-based nesting distances for identifying background and inlay geometry. It was read as part of an investigation of a browser-compatible algorithm. The exact remaining validation and output logic was truncated in the tool output.

## Facts
- File is a diagnostic-only Node script, not production JS, using 'use strict' and requiring fs and perf_hooks.performance.
- analyze(gray,w,h,includeMask=false,threshold=200) builds Uint8Array light and Int32Array white, ink, q buffers of length w*h, treating pixels above threshold as light.
- Non-light pixels compute overall bbox minX/minY/maxX/maxY and set inkEdge if any non-light pixel touches the canvas boundary; blank or boundary-touching input returns status fallback with reason blank or ink touches canvas boundary.
- Light regions are labeled via 4-connected flood fill using a queue, each region records area, edge flag, and bbox; ink regions are then labeled via 8-connected flood fill.
- Adjacency links are built between neighboring pixels to form bipartite sets wa (white region to ink regions) and ia (ink region to white regions).
- A bidirectional BFS from edge regions computes wd (white distance) and idist (ink distance) to estimate nesting depth; valid regions are non-edge regions with area at least 8.
- Background candidates are valid regions with wd equal to 2; selected regions are those with wd at least 4 and divisible by 4; summary includes lightRegions, inkRegions, validRegions, depths map, and bgCandidates.
- Fallback triggers when background count is not exactly one, or background bbox is less than 80 percent of the outer silhouette width or height, or some valid region has negative or odd distance.

## Concepts
- typed-array image analysis
- connected components labeling
- BFS distance transform
- 4-connected and 8-connected flood fill
- background region detection
- Node.js diagnostic script

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/browser_algorithm.cjs`

_Importance: 4 · Confidence: 1_
