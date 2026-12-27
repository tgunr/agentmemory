---
type: CommandRun
title: Measured outer diameter step in standoff_bottom.stl
description: Identified body-to-thread transition height via trimesh cross-section scan
resource: agentmemory://observation/obs_mtaih3c4_187fcc2d1048
tags: ["STL mesh analysis", "trimesh", "diameter step transition", "commandrun"]
timestamp: 2026-08-26T19:53:10.178028+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

A trimesh scan of the standoff_bottom STL measured radial extrema at 0.25mm height increments to locate where the outer diameter steps down from the body (34.290) to the thread (20.888). The transition sits between z=19.25 and z=19.50, with inner diameter constant at 16.764.

## Facts
- File analyzed: /Users/davec/.hermes/attachments/standoff_bottom.stl
- Axis center used: (198.50015259, 63.66933632)
- Body section outer diameter: 34.290 from z=18.75 to 19.25
- Thread section outer diameter: 20.888 from z=19.50 upward
- Inner diameter: 16.764 throughout scanned range
- Step transition occurs between z=19.25 and z=19.50 (approx z=19.375)

## Concepts
- STL mesh analysis
- trimesh
- diameter step transition

## Files
- `/Users/davec/.hermes/attachments/standoff_bottom.stl`

_Importance: 4 · Confidence: 1_
