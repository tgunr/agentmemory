---
type: CommandRun
title: Check extended attributes on MakerLook.app extensions (empty output)
description: xattr listing for MakerLookPreview.appex and MakerLookThumbnail.appex returned no attributes
resource: agentmemory://observation/obs_mucwefji_16b08851d08b
tags: ["macOS xattr", "extended attributes", "app extension (.appex)", "quarantine attribute", "macOS PlugIns", "commandrun"]
timestamp: 2026-09-22T16:38:15.338843+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 3
confidence: 1
---
# Summary

Inspected extended attributes on the MakerLookPreview and MakerLookThumbnail app extensions inside /Applications/MakerLook.app/Contents/PlugIns. Neither file has any xattr entries (or xattr could not read them, since stderr was discarded), which matters for checking quarantine flags or appex signing/entitlement metadata.

## Facts
- Command: xattr -l /Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex 2>/dev/null | head -40, then a separator, then the same for MakerLookThumbnail.appex
- Both appex paths produced no extended-attribute output; stderr was suppressed with 2>/dev/null
- Exit code 0, no error

## Concepts
- macOS xattr
- extended attributes
- app extension (.appex)
- quarantine attribute
- macOS PlugIns

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex`

_Importance: 3 · Confidence: 1_
