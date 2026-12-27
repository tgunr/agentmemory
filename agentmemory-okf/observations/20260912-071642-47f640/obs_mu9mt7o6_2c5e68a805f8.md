---
type: FileRead
title: Read /tmp/kilo_preload.txt containing IPC file-read handlers
description: Exposes hermes:readFileText and related preload/main-process IPC bridges
resource: agentmemory://observation/obs_mu9mt7o6_2c5e68a805f8
tags: ["IPC bridge (preload/main process)", "file preview with byte cap and truncation", "desktop plugin source loading", "fileread"]
timestamp: 2026-09-20T09:46:30.289878+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Observed the contents of /tmp/kilo_preload.txt, which defines both renderer-side IPC invocations and the main-process handler for hermes:readFileText. The handler enforces a 512 KiB preview cap and returns metadata plus UTF-8 text, with a comment explicitly warning that plugin sources loaded through this channel are truncated and only half-evaluated.

## Facts
- File path: /tmp/kilo_preload.txt, 1848 bytes, 40 lines, not binary, not truncated
- Preload exposes ipcRenderer.invoke channels: hermes:data-url-read-max:set, hermes:readFileText, hermes:readPluginSource, hermes:selectPaths, hermes:selectSavePath, hermes:writeClipboard, hermes:readClipboard, hermes:saveGatewayFile
- Main process handles hermes:readFileText via resolveReadableFileForIpc with TEXT_PREVIEW_SOURCE_MAX_BYTES cap, then reads up to TEXT_PREVIEW_MAX_BYTES (comment states 512 KiB)
- Read handler returns binary flag, byteSize, language from PREVIEW_LANGUAGE_BY_EXT, mimeType, resolved path, UTF-8 text, and truncated flag
- Comment warns hermes:readFileText is preview-only and silently truncates at 512 KiB, meaning runtime desktop plugins loading full source through this door would evaluate half a file

## Concepts
- IPC bridge (preload/main process)
- file preview with byte cap and truncation
- desktop plugin source loading

## Files
- `/tmp/kilo_preload.txt`

_Importance: 3 · Confidence: 1_
