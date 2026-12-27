---
type: CommandRun
title: Trimesh dimension analysis of standoff_bottom.stl and cono.stl in world coordinates
description: Diagnostic script computed bounds and thread/cone dimensions using raw world coords
resource: agentmemory://observation/obs_mtae7lhw_d150c8541841
tags: ["STL mesh analysis", "trimesh", "world coordinate centering", "thread pitch measurement", "commandrun"]
timestamp: 2026-08-26T17:53:48.689847+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

A diagnostic trimesh script analyzed two STL files using raw world coordinates, producing bounds and rough thread/cone dimensions. Radial and diameter calculations are unreliable because the parts are not centered at the origin; meshes must be re-centered before meaningful radial/pitch analysis. The crest z sampling also shows noisy pitch estimates due to uncentered geometry and tessellation.

## Facts
- standoff_bottom.stl bounds: X 181.355–215.645, Y 46.524–80.814, Z 0–46.482 mm (total height 46.482 mm)
- cono.stl bounds: X 708.317–756.311, Y 36.618–84.606, Z 0–42 mm
- Radial measurements from origin are invalid because meshes are offset in world space (e.g., standoff outer radius 225.6 mm, cone outer radius 758.8 mm)
- Thread region (z>20mm) height 26.477 mm; crest z positions sampled 22.06–22.64 mm with noisy 0.01–0.07 mm diffs
- Script did not center meshes before computing radial diameters/pitch

## Concepts
- STL mesh analysis
- trimesh
- world coordinate centering
- thread pitch measurement

## Files
- `/Users/davec/.hermes/attachments/standoff_bottom.stl`
- `/Users/davec/.hermes/attachments/cono.stl`

_Importance: 4 · Confidence: 1_
