---
type: FileRead
title: Read Slic3r Lua Plugin.cpp sandbox and parsing logic
description: Inspect plugin parsing and safe path resolution in /tmp/PS/src/slic3r-shared/src/Slic3r/App/Lua/Plugin.cpp
resource: agentmemory://observation/obs_mupoy6je_f973113b1829
tags: ["Lua plugin system", "path sandboxing", "canonicalization and lexically_relative traversal prevention", "std::ranges and tl::expected", "boost::filesystem", "Slic3r", "fileread"]
timestamp: 2026-10-01T15:30:40.149806+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 8
confidence: 1
---
# Summary

The file contains Slic3r's Lua plugin loading and path-safety implementation. The key logic is a sandbox check that canonicalizes paths and blocks traversal outside the plugin directory, protecting plugin file access. This matters for security and for understanding how plugin paths are validated.

## Facts
- File defines Plugin::parse, parse_plugin_type, to_string, is_path_in_sandbox, and SafeFileResolver for Slic3r Lua plugins.
- PLUGIN_TYPE_NAMES maps PluginType::ProjectPlugin to the string "project.plugin"; only project plugins are supported during parsing.
- parse requires a Lua "info" table with "id" and "type", optional "title", and prefixes the id with id_prefix.
- is_path_in_sandbox canonicalizes root and target with boost::filesystem::weakly_canonical, computes lexically_relative, and rejects empty or ".."-leading paths to prevent escape.
- SafeFileResolver joins paths to plugin_path.parent_path() and throws Biz::Lua::LuaException "Plugin '...' uses insecure path ..." when is_secure_path fails.

## Concepts
- Lua plugin system
- path sandboxing
- canonicalization and lexically_relative traversal prevention
- std::ranges and tl::expected
- boost::filesystem
- Slic3r

## Files
- `/tmp/PS/src/slic3r-shared/src/Slic3r/App/Lua/Plugin.cpp`

_Importance: 8 · Confidence: 1_
