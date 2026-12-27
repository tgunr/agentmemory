---
type: Search
title: Plugin execute function documented in Plugin_API.md
description: grep for 'function' in plugin API reference
resource: agentmemory://observation/obs_mupoypnm_aeff29b2b18e
tags: ["Plugin API", "execute function", "plugin development", "Lua table parameters", "search"]
timestamp: 2026-10-01T15:31:04.927922+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

A terminal grep searched /tmp/Plugin_API.md for occurrences of "function" and returned the first 60 matches. The results document the plugin API's required `execute(params)` entry point, its single-table argument sourced from `info.params`, and that UI values are pre-populated before invocation. This defines the core plugin execution contract.

## Facts
- Line 33: Plugin file must define an `execute` function that runs plugin logic
- Line 89: Section header "Plugin `execute` function"
- Line 91: `execute(params)` takes a single argument table based on `info.params` description
- Line 92: Parameter values are filled before calling by the user via UI built from the same description
- Line 110: Function definition `function execute(params)` appears
- Line 81: `name` (string) is the first argument passed to `execute()`

## Concepts
- Plugin API
- execute function
- plugin development
- Lua table parameters

## Files
- `/tmp/Plugin_API.md`

_Importance: 4 · Confidence: 1_
