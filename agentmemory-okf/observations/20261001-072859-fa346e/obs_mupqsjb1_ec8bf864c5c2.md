---
type: CommandRun
title: Git grep found PluginDialog and PluginSystem Lua plugin handling code
description: Slic3r repo at /tmp/PS, commit 30ef591 (3.0.0-alpha12)
resource: agentmemory://observation/obs_mupqsjb1_ec8bf864c5c2
tags: ["Lua plugin system", "PluginDialog", "Slic3r", "commandrun"]
timestamp: 2026-10-01T16:22:15.996083+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

A terminal command searched the Slic3r codebase for plugin dialog and parameter handling symbols. It located show_plugin in PluginDialog.cpp and the call site plus finalize_run in PluginSystem.cpp, revealing how the Lua plugin system invokes and finalizes plugin execution through a dialog.

## Facts
- HEAD commit: 30ef591 "Bumped up version to 3.0.0-alpha12"
- PluginDialog::show_plugin defined at src/slic3r-shared/src/Slic3r/App/Lua/PluginDialog.cpp:157
- PluginSystem calls m_dialog->show_plugin at PluginSystem.cpp:161
- PluginSystem::finalize_run defined at PluginSystem.cpp:170, called at line 147
- Search matched show_plugin, PluginDialog, on_apply, finalize_run in Lua App directory

## Concepts
- Lua plugin system
- PluginDialog
- Slic3r

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/PluginDialog.cpp`
- `src/slic3r-shared/src/Slic3r/App/Lua/PluginSystem.cpp`

_Importance: 4 · Confidence: 1_
