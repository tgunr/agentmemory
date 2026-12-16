---
type: FileRead
title: Read index.php excerpt
description: Inspecting client-side estimation logic in index.php
resource: agentmemory://observation/obs_mxonny5s_6674bb3a5966
tags: ["client-side estimation", "cost calculation", "JavaScript object mapping", "laser cutting", "CNC machining", "fileread"]
timestamp: 2026-12-15T12:06:03.952706+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 3
confidence: 1
---
# Summary

The user read a portion of index.php to examine the client-side cost estimation logic. This logic uses hardcoded material and size data to provide instant estimates in the UI.

## Facts
- The file contains a JavaScript-based instant estimate system mirroring cost/estimator.py.
- EST_MATERIALS object defines material types like MDF, Baltic Birch, and Hardwood with prices and thicknesses.
- EST_SIZES_BY_PROCESS defines size groupings (Small, Medium, Large) categorized by process (laser, cnc).
- EST_LEVEL_MIN defines complexity thresholds: simple:15, medium:35, complex:70, intricate:120.

## Concepts
- client-side estimation
- cost calculation
- JavaScript object mapping
- laser cutting
- CNC machining

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/index.php`

_Importance: 3 · Confidence: 1_
