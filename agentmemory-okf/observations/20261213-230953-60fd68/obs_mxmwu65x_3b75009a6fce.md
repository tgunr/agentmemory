---
type: CommandRun
title: Search plugin storage configuration
description: grep for storage and readonly patterns in plugin.ts
resource: agentmemory://observation/obs_mxmwu65x_3b75009a6fce
tags: ["plugin storage", "folder-scoped file access", "plugin lifecycle", "PluginStorage", "commandrun"]
timestamp: 2026-12-14T06:47:18.453025+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The user searched for storage-related definitions in the desktop plugin implementation. This revealed how plugin storage and file access are initialized and scoped within the plugin lifecycle.

## Facts
- Line 184 defines `storage: PluginStorage`
- Line 403 initializes storage via `createPluginStorage(pluginId)`
- Line 404 initializes files via `createPluginFiles(pluginId)`
- Plugin file access is folder-scoped to its own data and user-granted folders

## Concepts
- plugin storage
- folder-scoped file access
- plugin lifecycle
- PluginStorage

## Files
- `apps/desktop/src/contrib/plugin.ts`

_Importance: 4 · Confidence: 1_
