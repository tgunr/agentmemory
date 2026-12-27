---
type: FileRead
title: Path traversal protection in Plugin.cpp SafeFileResolver
description: Read lines 55-116 of Slic3r Lua Plugin.cpp from git HEAD
resource: agentmemory://observation/obs_mupql3u3_c544e3100b3d
tags: ["Path traversal protection", "C++ filesystem sandboxing", "Lua plugin system", "fileread"]
timestamp: 2026-10-01T16:16:29.352687+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Read C++ source showing Slic3r's sandboxed path resolution for Lua plugins. The SafeFileResolver prevents directory traversal by canonicalizing paths and rejecting any that escape the plugin directory, throwing LuaException on violation. The Plugin::parse function extracts plugin metadata (id, type, title) from the Lua info table.

## Facts
- File: src/slic3r-shared/src/Slic3r/App/Lua/Plugin.cpp, viewed via git show HEAD in /tmp/PS, lines 55-116
- SafeFileResolver resolves plugin file paths relative to plugin_path.parent_path() and rejects insecure paths via is_secure_path
- is_secure_path uses fs::weakly_canonical and lexically_relative; returns false if relative path is empty or starts with ".." indicating a path escape
- Insecure paths throw Biz::Lua::LuaException containing the plugin path and offending path string
- Plugin::parse reads the Lua "info" table, extracting id (with prefix), type, and optional title using sol::table and tl::unexpected error handling

## Concepts
- Path traversal protection
- C++ filesystem sandboxing
- Lua plugin system

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/Plugin.cpp`

_Importance: 5 · Confidence: 1_
