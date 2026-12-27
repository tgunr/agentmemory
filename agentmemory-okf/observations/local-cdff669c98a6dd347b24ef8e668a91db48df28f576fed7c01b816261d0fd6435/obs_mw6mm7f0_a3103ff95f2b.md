---
type: CommandRun
title: Inspected DXF file extended attributes and format
description: Terminal xattr and head inspection of a DXF file
resource: agentmemory://observation/obs_mw6mm7f0_a3103ff95f2b
tags: ["macOS extended attributes", "xattr", "DXF file format", "file quarantine", "Hazel tags", "macOS 扩展属性", "commandrun"]
timestamp: 2026-11-07T16:37:09.511582+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

The terminal command inspected extended attributes and content of a DXF file on the Desktop. The file carries multiple macOS xattrs including quarantine, Hazel revert data, and colored user tags (Yellow/Green). The DXF header confirms ASCII DXF format AC1021 with ANSI_1252 encoding and CR line endings; the file is approximately 1.95 MB with restrictive permissions.

## Facts
- Command ran xattr -l on /Users/davec/Applications/DXF Quick Look.app and /Users/davec/Desktop/1.dxf, plus head -c 300 and ls -la on the DXF file
- DXF file has extended attributes: com.apple.FinderInfo, com.apple.lastuseddate#PS, com.apple.macl, com.apple.metadata:_kMDItemUserTags, com.apple.quarantine, com.noodlesoft.Hazel.RevertData
- Hazel metadata shows user tags Yellow and Green on the DXF file
- com.apple.quarantine value: 0081;00000000;;
- DXF header indicates AC1021 version (AutoCAD 2007), ANSI_1252 codepage, CR line endings (^M)
- DXF file size: 1951621 bytes, permissions -rwx------@, owner davec:staff, modified Jan 5 2022
- Exit code 0, no errors

## Concepts
- macOS extended attributes
- xattr
- DXF file format
- file quarantine
- Hazel tags
- macOS 扩展属性

## Files
- `/Users/davec/Desktop/1.dxf`
- `/Users/davec/Applications/DXF Quick Look.app`

_Importance: 4 · Confidence: 1_
