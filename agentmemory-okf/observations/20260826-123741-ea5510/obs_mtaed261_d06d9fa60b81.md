---
type: CommandRun
title: Analyze thread pitch in standoff_bottom.stl
description: Compute crest/root z peaks via trimesh and scipy
resource: agentmemory://observation/obs_mtaed261_d06d9fa60b81
tags: ["STL mesh analysis", "thread pitch", "trimesh", "scipy.signal.find_peaks", "commandrun"]
timestamp: 2026-08-26T17:58:03.574971+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

The script measured thread geometry in the standoff bottom STL. Crest spacing suggests a median thread pitch near 4.2458, while root peaks are denser with a median gap near 1.4851.

## Facts
- Loaded /Users/davec/.hermes/attachments/standoff_bottom.stl with trimesh
- Selected vertices with z between 20.5 and 46
- Crest peaks (top 20% radius) found at z approximately 24.552, 27.736, 31.982, 36.227, 39.624, 44.082
- Crest z gaps approximately 3.1843, 4.2458, 4.2458, 3.3966, 4.458; median 4.2458
- Root peaks (bottom 20% radius) count 12 with median z gap 1.4851
- Command exited successfully with code 0

## Concepts
- STL mesh analysis
- thread pitch
- trimesh
- scipy.signal.find_peaks

## Files
- `/Users/davec/.hermes/attachments/standoff_bottom.stl`

_Importance: 5 · Confidence: 1_
