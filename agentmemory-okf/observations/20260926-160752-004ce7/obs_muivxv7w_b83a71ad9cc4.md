---
type: CommandRun
title: Inspected file header reveals DWG format inside PNG file
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_muivxv7w_b83a71ad9cc4
tags: ["file format identification", "DWG header", "AutoCAD file format", "strings command", "magic bytes", "commandrun"]
timestamp: 2026-09-26T21:11:59.560467+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the first 2000 bytes of a file with a .png extension, but the strings output revealed it is actually an AutoCAD DWG drawing file (version AC1021 / AutoCAD 2007). The HEADER section and CAD system variables were clearly visible, indicating the file extension does not match the actual file format.

## Facts
- Command: head -c 2000 /Users/davec/.hermes/images/upload_20260926_161114_1.png | strings | head -40
- File path: /Users/davec/.hermes/images/upload_20260926_161114_1.png
- File content begins with AutoCAD DWG HEADER section, not PNG data
- DWG version identifier: AC1021 (AutoCAD 2007 format)
- Maintenance version: 25; codepage: ANSI_1252
- System variables found: $ORTHOMODE, $REGENMODE, $FILLMODE, $TEXTSTYLE (Standard), $CLAYER, $CELTYPE (ByLayer), $CECOLOR
- Command exit code: 0, no error

## Concepts
- file format identification
- DWG header
- AutoCAD file format
- strings command
- magic bytes

## Files
- `/Users/davec/.hermes/images/upload_20260926_161114_1.png`

_Importance: 4 · Confidence: 1_
