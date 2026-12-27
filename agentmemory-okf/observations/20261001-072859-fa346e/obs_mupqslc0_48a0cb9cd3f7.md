---
type: FileRead
title: Inspected PluginDialog.cpp source for Lua plugin parameter UI
description: Read lines 157-240 from git HEAD via terminal
resource: agentmemory://observation/obs_mupqslc0_48a0cb9cd3f7
tags: ["C++ GUI", "Yoga layout", "Slic3r plugin system", "fileread"]
timestamp: 2026-10-01T16:22:18.621403+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

The agent read source lines 157-240 of PluginDialog.cpp from git HEAD to understand how Slic3r renders Lua plugin parameter dialogs. The code uses Yoga layout to create typed input controls and OK/Cancel buttons, where the Run button collects parameter values and invokes a stored process callback before closing.

## Facts
- File: src/slic3r-shared/src/Slic3r/App/Lua/PluginDialog.cpp
- show_plugin builds a dialog using Yoga layout, iterating plugin_meta.params
- Supported parameter types are string, float, int, and bool; other types trigger PANIC
- Dialog includes Run and Cancel buttons; Run collects values and calls m_process_function
- emplace_string_param creates a labeled row and stores a StringControl in m_param_controls

## Concepts
- C++ GUI
- Yoga layout
- Slic3r plugin system

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/PluginDialog.cpp`

_Importance: 3 · Confidence: 1_
