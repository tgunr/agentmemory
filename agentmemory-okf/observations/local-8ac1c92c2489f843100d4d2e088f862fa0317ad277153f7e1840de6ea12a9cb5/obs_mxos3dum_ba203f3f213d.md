---
type: CommandRun
title: Search for warp logs and diagnostic reports
description: Investigating potential crash logs and derived data for Warp
resource: agentmemory://observation/obs_mxos3dum_ba203f3f213d
tags: ["crash log analysis", "macOS diagnostic reports", "Xcode DerivedData", "commandrun"]
timestamp: 2026-12-15T14:10:02.590938+00:00
source: agentmemory
session_id: local-8ac1c92c2489f843100d4d2e088f862fa0317ad277153f7e1840de6ea12a9cb5
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic command to locate crash logs and developer artifacts related to Warp. No matching files were found in the specified directories, suggesting logs might be elsewhere or the issue isn't captured in standard locations.

## Facts
- Searched for 'volumes/sources' in ~/Library/Logs and ~/Library/Application Support/dev.warp.WarpOss/
- Attempted to list recent diagnostic reports matching 'warp' or 'openwarp'
- Attempted to locate Warp-related Xcode DerivedData
- The command returned no specific log files or directory entries in the provided output

## Concepts
- crash log analysis
- macOS diagnostic reports
- Xcode DerivedData

## Files
- `~/Library/Logs/`
- `~/Library/Application Support/dev.warp.WarpOss/`
- `~/Library/Logs/DiagnosticReports`
- `~/Library/Developer/Xcode/DerivedData`

_Importance: 3 · Confidence: 1_
