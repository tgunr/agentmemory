---
type: CommandRun
title: Found DESKTOP_PLUGINS_DIR usage in Electron code
description: Searched electron/*.ts for DESKTOP_PLUGINS_DIR references
resource: agentmemory://observation/obs_mu9ilwtg_f0502c94a314
tags: ["Desktop plugins directory", "Electron filesystem IPC", "Path resolution", "commandrun"]
timestamp: 2026-09-20T07:48:51.169712+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A grep command searched for DESKTOP_PLUGINS_DIR across Electron TypeScript files and found five matches across two files. The constant defines the desktop plugins directory name and is used both for scoped profile plugin paths and for ensuring the plugins directory exists in the filesystem IPC layer.

## Facts
- DESKTOP_PLUGINS_DIR is defined as 'desktop-plugins' in electron/desktop-plugins-root.ts line 21
- It is referenced in electron/desktop-plugins-root.ts line 107 for scoped plugin root path
- It is imported and used in electron/fs-ipc.ts lines 12, 103, and 116 for ensureDir operations

## Concepts
- Desktop plugins directory
- Electron filesystem IPC
- Path resolution

## Files
- `electron/desktop-plugins-root.ts`
- `electron/fs-ipc.ts`

_Importance: 5 · Confidence: 1_
