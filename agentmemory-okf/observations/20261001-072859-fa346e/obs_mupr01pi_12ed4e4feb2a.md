---
type: file_edit
title: Removed dot-to-slash translation in sandboxed_require
description: test_plugin.lua module path resolution aligned with real host behavior
resource: agentmemory://observation/obs_mupr01pi_12ed4e4feb2a
tags: ["Lua module loading", "require path resolution", "dot-to-slash translation", "PackageRegistry::safe_require", "sandboxed_require", "file_edit"]
timestamp: 2026-10-01T16:28:06.436152+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The patch removed dot-to-slash translation from sandboxed_require in test_plugin.lua so the module name is treated as a relative path directly. This matches the real host's PackageRegistry::safe_require behavior and fixes a masking issue where require("lib.geometry") would incorrectly resolve due to the translation.

## Facts
- Modified /Users/davec/src/prusaslicer-plugins/mb-tests/test_plugin.lua
- Changed sandboxed_require from dofile(name:gsub("%.", "/") .. ".lua") to dofile(name .. ".lua")
- Real host require is PackageRegistry::safe_require calling m_path_resolver(module_name + ".lua") with NO dot->slash translation
- Previous translation masked a bug where plugin used require("lib.geometry")
- Patch applied successfully; lint skipped (no linter for .lua files)

## Concepts
- Lua module loading
- require path resolution
- dot-to-slash translation
- PackageRegistry::safe_require
- sandboxed_require

## Files
- `/Users/davec/src/prusaslicer-plugins/mb-tests/test_plugin.lua`

_Importance: 5 · Confidence: 1_
