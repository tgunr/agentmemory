---
type: FileRead
title: IPC file read handlers with different byte limits
description: Electron main.ts IPC handlers for hermes:readFileText and hermes:readPluginSource
resource: agentmemory://observation/obs_mu9msz8u_ccf5623045b7
tags: ["Electron IPC handlers", "IPC file read limits", "maxBytes truncation", "fileread"]
timestamp: 2026-09-20T09:46:19.370565+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Read a temporary file containing Electron IPC main process handlers. The preview read handler truncates at 512 KiB while the plugin source handler allows up to 16 MiB, showing different size caps for different file reading purposes.

## Facts
- File /tmp/kilo_ipc.txt contains 18 lines (984 bytes) of Electron main.ts IPC handler code
- hermes:readFileText handler at line 16895 silently truncates at TEXT_PREVIEW_SOURCE_MAX_BYTES (512 KiB)
- hermes:readPluginSource handler at line 16924 uses PLUGIN_SOURCE_MAX_BYTES = 16 * 1024 * 1024 (16 MiB)
- Both handlers call resolveReadableFileForIpc with purpose strings 'Text preview' and 'Plugin source'

## Concepts
- Electron IPC handlers
- IPC file read limits
- maxBytes truncation

## Files
- `/tmp/kilo_ipc.txt`

_Importance: 5 · Confidence: 1_
