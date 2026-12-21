---
type: CommandRun
title: Check extended attributes on MakerLook appex binaries
description: xattr -l on Preview and Thumbnail extensions returned no attributes
resource: agentmemory://observation/obs_mucwegcs_3149efa61a89
tags: ["macOS extended attributes", "xattr", "app extension binary inspection", "appex PlugIns", "quarantine attribute", "commandrun"]
timestamp: 2026-09-22T16:38:16.394050+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 2
confidence: 1
---
# Summary

Inspected extended attributes on the MakerLook Preview and Thumbnail app extension Mach-O binaries. Neither binary has any xattrs (e.g., no com.apple.quarantine or provenance markers), and both paths exist since xattr produced no errors.

## Facts
- Ran xattr -l on /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/MacOS/MakerLookPreview
- Ran xattr -l on /Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex/Contents/MacOS/MakerLookThumbnail
- Both commands suppressed stderr with 2>/dev/null and limited output with head -40
- Output was only the "---" separator; no extended attributes listed for either binary
- Exit code 0; timeout 30

## Concepts
- macOS extended attributes
- xattr
- app extension binary inspection
- appex PlugIns
- quarantine attribute

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/MacOS/MakerLookPreview`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex/Contents/MacOS/MakerLookThumbnail`

_Importance: 2 · Confidence: 1_
