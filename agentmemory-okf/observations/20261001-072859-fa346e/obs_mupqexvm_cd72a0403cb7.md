---
type: file_write
title: Lua diagnostic script written for PrusaSlicer plugin loading debug
description: Debugging why com.davec.multiboard plugin does not appear in menu
resource: agentmemory://observation/obs_mupqexvm_cd72a0403cb7
tags: ["PrusaSlicer plugin loading", "Lua plugin manifest validation", "com.davec.multiboard", "PluginBundle::load_plugins", "file_write"]
timestamp: 2026-10-01T16:11:41.694199+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A diagnostic Lua script was created to mirror PrusaSlicer's C++ plugin loading rules exactly, in order to determine why the com.davec.multiboard plugin is missing from the menu. The script loads manifest.json, scans all .lua files under the bundle root and subdirectories, applies the same validation checks (info table, type, execute function, menu path), and reports which plugins would register versus which are rejected and why.

## Facts
- Wrote diagnose_load.lua to /Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/diagnose_load.lua
- Script replicates C++ Plugin::parse() and PluginBundle::load_plugins() decision logic in Lua
- Checks manifest.json id/version, scans .lua files excluding tools/, validates info table, type == "project.plugin", execute function, and menu string
- 3389 bytes written; directories created; file verified
- Lint status skipped (no linter for .lua files)

## Concepts
- PrusaSlicer plugin loading
- Lua plugin manifest validation
- com.davec.multiboard
- PluginBundle::load_plugins

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/tools/diagnose_load.lua`

_Importance: 5 · Confidence: 1_
