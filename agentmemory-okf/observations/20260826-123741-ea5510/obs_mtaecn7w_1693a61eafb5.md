---
type: CommandRun
title: Thread pitch measurement from STL failed - no peaks detected
description: Python script analyzing standoff_bottom.stl thread helix
resource: agentmemory://observation/obs_mtaecn7w_1693a61eafb5
tags: ["STL mesh analysis", "thread pitch measurement", "trimesh", "NumPy", "commandrun"]
timestamp: 2026-08-26T17:57:44.201783+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

A Python script attempted to measure thread pitch by finding radial maxima in narrow angular wedges of a 3D STL mesh. It returned empty results with NaN median pitch at both tested angles, indicating the wedge selection or peak detection criteria did not capture actual thread geometry. The failure suggests the mesh may lack clear thread features in those regions or the center point/radius threshold is incorrect.

## Facts
- Command: python3 script using trimesh and numpy to measure thread pitch
- Input mesh: /Users/davec/.hermes/attachments/standoff_bottom.stl
- Wedge center: [198.50015259, 63.66933632], tested near 0 deg (+X) and 90 deg (pi/2)
- Filters: z > 20 mm, radial distance > 10.5 mm, angular wedge width 0.15 rad
- Result: empty peaks array at both angles, median pitch = nan mm
- Warnings: RuntimeWarning mean of empty slice, invalid value in scalar divide

## Concepts
- STL mesh analysis
- thread pitch measurement
- trimesh
- NumPy

## Files
- `/Users/davec/.hermes/attachments/standoff_bottom.stl`

_Importance: 5 · Confidence: 1_
