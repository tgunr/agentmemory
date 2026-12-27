---
type: Search
title: G-code tool change command count in Multiboard file
description: Searched for T-codes (tool changes) in a 3D print G-code file
resource: agentmemory://observation/obs_mupii3lz_6515ac3397f4
tags: ["G-code", "T-code tool change", "3D printing", "search"]
timestamp: 2026-10-01T12:30:12.163060+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

Searched the Multiboard G-code file for tool change commands (T-codes) using a regex pattern. Three tool change lines were found, indicating the print uses three distinct tools or extruders. This is a routine search operation to inspect G-code structure.

## Facts
- Tool: search_files with output_mode count
- File: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- Pattern: ^T[0-9] (lines starting with T followed by a digit)
- Total count: 3 matches found in 1 file

## Concepts
- G-code
- T-code tool change
- 3D printing

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 3 · Confidence: 1_
