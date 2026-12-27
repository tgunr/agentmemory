---
type: FileRead
title: Read diagnose_load.lua diagnostic script
description: /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/diagnose_load.lua
resource: agentmemory://observation/obs_mupqfd75_c614e5733fcb
tags: ["Lua plugin loading", "PrusaSlicer plugin bundle", "diagnose_load.lua", "plugin manifest validation", "fileread"]
timestamp: 2026-10-01T16:12:01.550824+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Read a Lua diagnostic tool that mirrors PrusaSlicer's plugin loader decision points exactly. It loads manifest.json, scans the bundle for .lua files (excluding tools), executes each in an isolated environment, and validates info/type/execute to determine which plugins would appear in the menu. This reveals the expected plugin structure and rejection criteria for the com.davec.multiboard bundle.

## Facts
- Script replicates PrusaSlicer C++ Plugin::parse() + PluginBundle::load_plugins() to debug why com.davec.multiboard is missing from the menu
- Parses manifest.json via regex for id and version, builds prefix = manifest.id .. "."
- Enumerates .lua files under bundle root and subdirs, excluding */tools/*
- Loads each plugin file in a fresh private environment to prevent global leakage
- Acceptance rules: info must be a table, info.type must be "project.plugin", execute must be a function; full id = manifest.id .. "." .. info.id
- Menu string is split on "/" for display; prints OK / REJECTED / skip (no info) / syntax/runtime errors per file

## Concepts
- Lua plugin loading
- PrusaSlicer plugin bundle
- diagnose_load.lua
- plugin manifest validation

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/diagnose_load.lua`

_Importance: 5 · Confidence: 1_
