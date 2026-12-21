---
type: CommandRun
title: Python STL wall-fitting script crashed on empty height slice
description: Analyzing standoff_bottom.stl with trimesh, numpy, and scipy
resource: agentmemory://observation/obs_mtaeb0g0_b88ae94b6588
tags: ["STL mesh processing", "Circle fitting / least squares", "trimesh", "scipy.optimize Nelder-Mead", "commandrun"]
timestamp: 2026-08-26T17:56:28.030726+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 5
confidence: 1
---
# Summary

A Python analysis script attempted to fit circular cross-sections to the outer wall of an STL standoff part at multiple heights using trimesh, numpy, and scipy.optimize. The first fit at z=0 succeeded, but the script crashed on the next height slice because no vertices fell within the selection mask, causing numpy.percentile to operate on an empty array. The intended radial thread profile measurement about the true axis was aborted before completion.

## Facts
- Script loaded /Users/davec/.hermes/attachments/standoff_bottom.stl with trimesh and computed bbox center (cx, cy)
- fit_wall(z) selects vertices within ±0.6 of height z, takes the outer 30% farthest from center as the shell, and fits a circle via scipy.optimize Nelder-Mead
- First fit at z=0.00 succeeded: axis=(198.500, 63.669), R=17.145
- Crashed at the next height (z=5) with IndexError in numpy.percentile: index -1 out of bounds for axis 0 with size 0, meaning no vertices matched the height mask and the shell was empty
- Exit code was 0 despite the Python traceback; the planned mean-axis and radial thread profile measurements were not completed

## Concepts
- STL mesh processing
- Circle fitting / least squares
- trimesh
- scipy.optimize Nelder-Mead

## Files
- `/Users/davec/.hermes/attachments/standoff_bottom.stl`

_Importance: 5 · Confidence: 1_
