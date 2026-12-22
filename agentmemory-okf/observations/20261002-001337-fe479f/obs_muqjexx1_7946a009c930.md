---
type: CommandRun
title: DXF files are iCloud placeholders, unreadable locally
description: macOS terminal inspection of /Users/davec/Desktop/DXF/dxf-out/
resource: agentmemory://observation/obs_muqjexx1_7946a009c930
tags: ["iCloud Drive dataless placeholders", "macOS compressed,dataless file flags", "iCloud Drive placeholder", "commandrun"]
timestamp: 2026-10-02T05:43:30.610422+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Inspected DXF files on a macOS Desktop; all target files carry the "compressed,dataless" iCloud Drive placeholder flag, meaning their content is not stored locally and cannot be read by head until downloaded. No filenames contain "icloud". This indicates files were offloaded to iCloud and are not available for local processing without first being recalled.

## Facts
- 1000_colorized.dxf: 8,949,856 bytes, flags compressed,dataless, modified Sep 28 11:05:48 2026
- 1001_colorized.dxf: 776,819 bytes, flags compressed,dataless, modified Sep 28 11:05:58 2026
- attachments/13.dxf: 457,291 bytes, flags compressed,dataless, modified Sep 27 04:55:38 2026
- head fails with "Error reading" on all three files because they are iCloud dataless placeholders
- grep for "icloud" in dxf-out/ directory listing returned 0 matches

## Concepts
- iCloud Drive dataless placeholders
- macOS compressed,dataless file flags
- iCloud Drive placeholder

## Files
- `/Users/davec/Desktop/DXF/dxf-out/1000_colorized.dxf`
- `/Users/davec/Desktop/DXF/dxf-out/1001_colorized.dxf`
- `/Users/davec/Desktop/DXF/image-classifier/attachments/13.dxf`

_Importance: 5 · Confidence: 1_
