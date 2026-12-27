---
type: Search
title: Found filament_settings_id metadata in G-code file
description: Searched Multiboard G-code for filament settings assignments
resource: agentmemory://observation/obs_mupt3e68_8afddee95dfc
tags: ["G-code metadata", "filament settings", "3D printing", "search"]
timestamp: 2026-10-01T17:26:41.789142+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 2
confidence: 1
---
# Summary

Searched a Multiboard 3D print G-code file for filament_settings_id metadata using grep. Found a single metadata line containing five filament assignments alternating between Generic PETG @XL 0.6 and Breakaway PLA @XL 0.6. Both search patterns matched the same line, confirming the metadata format is consistently prefixed with a semicolon comment marker.

## Facts
- File: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- Command used: grep -m1 '; filament_settings_id' and grep -m1 'filament_settings_id'
- Metadata line: ; filament_settings_id = "Generic PETG @XL 0.6";"Breakaway PLA @XL 0.6";"Breakaway PLA @XL 0.6";"Generic PETG @XL 0.6";"Generic PETG @XL 0.6"
- Both semicolon-prefixed and plain searches returned identical results
- Exit code: 0

## Concepts
- G-code metadata
- filament settings
- 3D printing

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 2 · Confidence: 1_
