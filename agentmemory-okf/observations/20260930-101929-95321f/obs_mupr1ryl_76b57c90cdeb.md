---
type: CommandRun
title: Inspect Multiboard G-code mounts and settings
description: Verified SMB volume mounts and PrusaSlicer G-code metadata for a 0.6 mm nozzle print
resource: agentmemory://observation/obs_mupr1ryl_76b57c90cdeb
tags: ["macOS volume mounts", "SMB smbfs mounts", "PrusaSlicer G-code", "tool change T4", "nozzle diameter metadata", "filament settings ID", "commandrun"]
timestamp: 2026-10-01T16:29:27.114963+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

Inspected mounted volumes and a Multiboard G-code file to confirm accessible paths and printer settings. The SMB project share is mounted at /Volumes/projects, and the G-code contains T4 tool-change commands plus 0.6 mm nozzle metadata, indicating a readable XL 0.6 PETG/PLA setup.

## Facts
- Mount output shows SMB shares mounted by user davec, including //davec@SAMBA/projects on /Volumes/projects and //davec@SAMBA/davec on /Volumes/davec.
- /Volumes/projects/3D/Multiboard exists and is owned by davec:staff with permissions drwx------ and modification time Oct 1 11:25.
- The target G-code is /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode.
- Grep found T4 S1 L0 D0 tool-change lines at file lines 2214, 2266, and 2284; line 2266 includes the comment "pick the tool".
- G-code metadata reports nozzle_diameter = 0.6,0.6,0.6,0.6,0.6 and filament_settings_id includes Generic PETG @XL 0.6 and Breakaway PLA @XL 0.6.
- The terminal command exited with code 0 and no error.

## Concepts
- macOS volume mounts
- SMB smbfs mounts
- PrusaSlicer G-code
- tool change T4
- nozzle diameter metadata
- filament settings ID

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 3 · Confidence: 1_
