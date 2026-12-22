---
type: CommandRun
title: Scanned 3MF metadata files in Multiboard project
description: Python zipfile inspection of all .3mf files under /Volumes/projects/Multiboard
resource: agentmemory://observation/obs_mv2pbnde_38a7e3f898af
tags: ["3MF file format", "PrusaSlicer metadata", "zip archive inspection", "commandrun"]
timestamp: 2026-10-10T18:02:08.784270+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 4
confidence: 1
---
# Summary

A Python script using zipfile recursively scanned the Multiboard project directory for .3mf files and printed their internal metadata entries. The inspection revealed that some files contain rich PrusaSlicer/Slic3r project configuration while others are bare 3MF models with no metadata, which is relevant for understanding how print settings are stored in these files.

## Facts
- 7 .3mf files found recursively under /Volumes/projects/Multiboard
- Stack.3mf has 7 internal files including Slic3r_PE.config (33082 bytes) and Prusa_Slicer_wipe_tower_information.xml (157 bytes)
- Multiboard.3mf, two Demo Pack plates, and restored plate contain PrusaSlicer3_project.json (~72-74KB each)
- Three demo pack .3mf files are minimal with only 3 files: [Content_Types].xml, 3D/3dmodel.model, _rels/.rels
- All files are standard 3MF zip containers with thumbnail.png where metadata is present

## Concepts
- 3MF file format
- PrusaSlicer metadata
- zip archive inspection

## Files
- `/Volumes/projects/Multiboard/Stack.3mf`
- `/Volumes/projects/Multiboard/Multiboard.3mf`
- `/Volumes/projects/Multiboard/Multiboard_Demo_Pack_(FREE)/Demo Pack Parts 2 - Plate 3(restored).3mf`
- `/Volumes/projects/Multiboard/Multiboard_Demo_Pack_(FREE)/Multiboard Demo Pack - 6x6 Tile.3mf`
- `/Volumes/projects/Multiboard/Multiboard_Demo_Pack_(FREE)/Multiboard Demo Pack - Parts 1.3mf`
- `/Volumes/projects/Multiboard/Multiboard_Demo_Pack_(FREE)/Demo Pack Parts 2 - Plate 3.3mf`
- `/Volumes/projects/Multiboard/Multiboard_Demo_Pack_(FREE)/Multiboard Demo Pack - Blank Label.3mf`

_Importance: 4 · Confidence: 1_
