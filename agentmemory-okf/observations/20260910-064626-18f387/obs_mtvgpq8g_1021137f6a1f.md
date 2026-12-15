---
type: Search
title: Web search for Onefinity CNC Y-axis soft limit error
description: Investigating "Y axis position < minimum soft limit 0mm" error
resource: agentmemory://observation/obs_mtvgpq8g_1021137f6a1f
tags: ["CNC soft limits", "G-code execution error", "Y-axis positioning", "Onefinity CNC troubleshooting", "search"]
timestamp: 2026-09-10T11:47:03.557101+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 3
confidence: 1
---
# Summary

The search identifies a common error on Onefinity CNC machines where the software prevents movement because the requested Y-coordinate is below the configured 0mm soft limit. This typically happens due to G-code toolpaths, probing, or work coordinate offsets that attempt to access negative Y space.

## Facts
- Error occurs when G-code commands move the Y-axis to a negative coordinate (e.g., -0.254mm, -6.708mm, -13.97mm).
- The minimum soft limit is set to 0mm, preventing any movement into negative Y space.
- Common triggers include toolpath alignment, surfacing wasteboards, or probing routines.
- Issues reported across various models including Journeyman, X35/X50, and Original/PRO series.

## Concepts
- CNC soft limits
- G-code execution error
- Y-axis positioning
- Onefinity CNC troubleshooting

## Files
- `./upload/Surface.nc`

_Importance: 3 · Confidence: 1_
