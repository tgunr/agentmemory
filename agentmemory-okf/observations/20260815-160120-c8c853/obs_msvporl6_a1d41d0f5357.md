---
type: CommandRun
title: Analyze STL geometry differences
description: Comparing Y-axis extents of scoop_on and scoop_off STL files across Z-slices
resource: agentmemory://observation/obs_msvporl6_a1d41d0f5357
tags: ["STL parsing", "geometric analysis", "Z-slicing", "mesh comparison", "commandrun"]
timestamp: 2026-08-16T11:18:32.865174+00:00
source: agentmemory
session_id: 20260815_160120_c8c853
importance: 5
confidence: 1
---
# Summary

A Python script was executed to parse STL files and compare the Y-axis extent (front surface) of two models (scoop_on vs scoop_off) across various Z-height intervals. This helps identify where the geometry actually differs or where parts are missing.

## Facts
- Analyzed /tmp/scoop_on.stl and /tmp/scoop_off.stl using Z-band slicing.
- Geometry is nearly identical in most bands, with slight variations around Z=[6, 9.5].
- A significant gap (no geometry) exists between Z=10 and Z=18.
- Max Y values are approximately 60-62 units in most populated bands.

## Concepts
- STL parsing
- geometric analysis
- Z-slicing
- mesh comparison

## Files
- `/tmp/scoop_on.stl`
- `/tmp/scoop_off.stl`
- `/tmp/slice.py`

_Importance: 5 · Confidence: 1_
