---
type: CommandRun
title: Trimesh analysis of cone STL bore and outer profile
description: Analyzed /Users/davec/.hermes/attachments/cono.stl with Python/trimesh
resource: agentmemory://observation/obs_mtaedmbf_a5569a15b68c
tags: ["trimesh", "STL mesh analysis", "cone bore profile", "helical thread detection", "commandrun"]
timestamp: 2026-08-26T17:58:29.688562+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 4
confidence: 1
---
# Summary

A Python script loaded the cone STL and measured vertex radii relative to the XY centerline. It profiled the inner bore and outer diameter along z and checked fixed-z slices for helical thread-like radius variation. The bore is roughly 37 mm for the first 16 mm, expands near z=18, then narrows toward the tip, while the outer diameter tapers from about 48 mm to about 12.7 mm.

## Facts
- Fixed-z bore radius range was ~18.49-20.18 mm (diameter ~36.99-40.36 mm) at z=5, z=10, and z=15, with 41-46 local peaks per slice.
- Inner bore diameter was ~37.0 mm from z=0 to z=16, rose to ~48.0 mm at z=18, then tapered to ~6.44 mm at z=32 and ~11.1 mm at z=34-36.
- Outer diameter was ~48.0 mm at z=0, ~40.36 mm from z=4 to z=16, then tapered to ~12.71 mm at z=36.
- No clear single sinusoidal/helical radius modulation was reported; fixed-z radius variation appeared as many small local peaks.

## Concepts
- trimesh
- STL mesh analysis
- cone bore profile
- helical thread detection

## Files
- `/Users/davec/.hermes/attachments/cono.stl`

_Importance: 4 · Confidence: 1_
