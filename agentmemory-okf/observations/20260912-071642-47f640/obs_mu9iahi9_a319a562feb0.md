---
type: CommandRun
title: Inspected electron/main.ts IPC read handlers
description: hermes:readFileText preview vs hermes:readPluginSource full source
resource: agentmemory://observation/obs_mu9iahi9_a319a562feb0
tags: ["IPC handlers", "Electron main process", "file read truncation", "plugin source loading", "desktop plugins", "EFBIG", "commandrun"]
timestamp: 2026-09-20T07:39:58.110356+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

The terminal inspected electron/main.ts around lines 16815-16850, revealing two IPC handlers: hermes:readFileText for text preview (capped at 512 KiB with silent truncation) and hermes:readPluginSource for full plugin source (16 MiB cap, hard EFBIG error instead of truncation). This matters because plugins using the preview door would only evaluate half a file, while the plugin source handler provides a dedicated generous read path.

## Facts
- ipcMain.handle('hermes:readFileText', ...) reads text files using resolveReadableFileForIpc with maxBytes: TEXT_PREVIEW_SOURCE_MAX_BYTES and purpose: 'Text preview'
- TEXT_PREVIEW_MAX_BYTES is 512 KiB; readFileText silently truncates at this limit
- PLUGIN_SOURCE_MAX_BYTES = 16 * 1024 * 1024 (16 MiB)
- ipcMain.handle('hermes:readPluginSource', ...) loads full plugin source through a dedicated generous cap with hard EFBIG (via maxBytes) instead of truncation
- Code inspected via sed -n '16815,16850p' in electron/main.ts; grep for resolveReadableFileForIpc export followed

## Concepts
- IPC handlers
- Electron main process
- file read truncation
- plugin source loading
- desktop plugins
- EFBIG

## Files
- `~/.hermes/hermes-agent/apps/desktop/electron/main.ts`

_Importance: 5 · Confidence: 1_
