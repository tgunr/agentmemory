---
type: CommandRun
title: Inspected sample DXF folder and frontend folder-picker logic
description: Ran ls and grep from /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muvd40p7_3eb74540ce1d
tags: ["folder selection UI", "file picker", "currentPath state", "browseTarget", "commandrun"]
timestamp: 2026-10-05T14:45:54.182886+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

Explored the sample directory and frontend code to understand how ImgTagPlus selects default folders. The UI uses three browse buttons backed by a browseTarget state variable, with currentPath tracking the selected folder and driving the viewer summary display.

## Facts
- Command listed /Users/davec/Desktop/DXF/Samples/ containing DXF files, previews, XMP sidecars, and print outputs
- imgtagplus/static/main.js defines browseTarget (input/output/viewer) at line 140 and initializes currentPath to '' at line 145
- Viewer summary renders images from viewerState.currentPath at line 322
- Browse buttons exist for input (line 87), output (line 102), and viewer (line 314) in index.html

## Concepts
- folder selection UI
- file picker
- currentPath state
- browseTarget

## Files
- `/Users/davec/Desktop/DXF/Samples/`
- `imgtagplus/static/main.js`
- `imgtagplus/static/index.html`

_Importance: 5 · Confidence: 1_
