---
type: CommandRun
title: Check panelrender systemd status and file metadata
description: Inspecting timer/service status and macOS-style extended attributes
resource: agentmemory://observation/obs_mxnqgeou_d4ff03546702
tags: ["systemd timer", "systemd service", "extended attributes", "getfattr", "macOS metadata", "kMDItemUserTags", "commandrun"]
timestamp: 2026-12-14T20:36:24.798151+00:00
source: agentmemory
session_id: local-1465e860f68fdbed47b59e14a644df6c4b437e8ce3cdefca0df0bc216ccd4ddc
importance: 4
confidence: 1
---
# Summary

The user checked the health of the hourly panel rendering background task and investigated if specific macOS metadata tags were present on a DXF file. The systemd services are functioning correctly, but the expected extended attributes are missing from the target file.

## Facts
- panelrender.timer is active (waiting) and triggers panelrender.service hourly.
- panelrender.service last ran successfully at 14:00:01 CST, rendering 228 items (0 failures).
- Attempt to retrieve macOS metadata tags (_kMDItemUserTags) via getfattr on /beta/design/Laser/Panels/Categories/Art_Nouveau/1149.dxf returned "No such attribute".

## Concepts
- systemd timer
- systemd service
- extended attributes
- getfattr
- macOS metadata
- kMDItemUserTags

## Files
- `/etc/systemd/system/panelrender.timer`
- `/etc/systemd/system/panelrender.service`
- `/beta/design/Laser/Panels/Categories/Art_Nouveau/1149.dxf`

_Importance: 4 · Confidence: 1_
