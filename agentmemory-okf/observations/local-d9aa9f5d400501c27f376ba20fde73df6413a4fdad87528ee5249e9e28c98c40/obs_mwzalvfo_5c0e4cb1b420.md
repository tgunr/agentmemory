---
type: CommandRun
title: osascript AppleScript test failed with parameter mismatch error
description: Terminal command testing AppleScript category selection with fake DXF file input
resource: agentmemory://observation/obs_mwzalvfo_5c0e4cb1b420
tags: ["AppleScript", "osascript", "AppleScript error -1721 parameter mismatch", "commandrun"]
timestamp: 2026-11-27T18:06:17.700098+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

A terminal command tested an AppleScript directly using osascript with a fake DXF file input. The script failed with AppleScript error -1721 because the on run {input, parameters} handler signature did not match how osascript passed the file path argument, causing the test to exit with code 1 after 908ms.

## Facts
- osascript command ran for 908ms and exited with code 1 (error)
- AppleScript error -1721: "/Volumes/design/Laser/Panels/DXF/10.dxf" doesn't match parameters {input, parameters} for run
- Script defined on run {input, parameters} but osascript was called with a positional file path argument
- Script targets category base /Volumes/design/Laser/Panels/Categories and test file /Volumes/design/Laser/Panels/DXF/10.dxf
- Intent was to list subfolders of Categories and prompt user to choose one via choose from list

## Concepts
- AppleScript
- osascript
- AppleScript error -1721 parameter mismatch

## Files
- `/Volumes/design/Laser/Panels/Categories`
- `/Volumes/design/Laser/Panels/DXF/10.dxf`

_Importance: 5 · Confidence: 1_
