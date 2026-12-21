---
type: CommandRun
title: List MakerLook Quick Look extension binaries
description: Inspected Contents/MacOS directories for Preview and Thumbnail app extensions
resource: agentmemory://observation/obs_mucweekb_f82455385f8c
tags: ["macOS app extension (.appex)", "Quick Look Preview extension", "Quick Look Thumbnail extension", "Finder Quick Look plugin", "commandrun"]
timestamp: 2026-09-22T16:38:14.070930+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 2
confidence: 1
---
# Summary

The agent verified the presence and metadata of the executables in both MakerLook.app Quick Look extension bundles. Each extension's MacOS directory contains a single binary, confirming the Preview and Thumbnail extensions are packaged and present at the expected paths.

## Facts
- MakerLookPreview.appex/Contents/MacOS contains only MakerLookPreview (3,945,168 bytes, executable, root:wheel, Aug 11 13:58)
- MakerLookThumbnail.appex/Contents/MacOS contains only MakerLookThumbnail (3,861,152 bytes, executable, root:wheel, Aug 11 13:58)
- Both appex MacOS directories are modified Sep 22 03:31 and owned by root:wheel with mode drwxr-xr-x
- Command exited with code 0

## Concepts
- macOS app extension (.appex)
- Quick Look Preview extension
- Quick Look Thumbnail extension
- Finder Quick Look plugin

## Files
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookPreview.appex/Contents/MacOS/MakerLookPreview`
- `/Applications/MakerLook.app/Contents/PlugIns/MakerLookThumbnail.appex/Contents/MacOS/MakerLookThumbnail`

_Importance: 2 · Confidence: 1_
