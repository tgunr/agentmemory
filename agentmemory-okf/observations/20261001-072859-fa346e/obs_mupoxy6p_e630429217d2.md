---
type: CommandRun
title: Check PrusaSlicer Lua script directory and app bundle location
description: Listed PrusaSlicer lua folder and PrusaSlicer .app paths on macOS
resource: agentmemory://observation/obs_mupoxy6p_e630429217d2
tags: ["PrusaSlicer Lua scripting", "macOS application bundle", "PrusaSlicer 3.0.0-alpha11", "commandrun"]
timestamp: 2026-10-01T15:30:29.325860+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 2
confidence: 1
---
# Summary

A shell check inspected PrusaSlicer configuration locations on macOS. The lua directory under PrusaSlicer3-dev is empty, while the application bundle PrusaSlicer-3.0.0-alpha11.app is installed in /Applications. This indicates no user Lua scripts/plugins are currently present in the development profile directory.

## Facts
- /Users/davec/Library/Application Support/PrusaSlicer3-dev/lua exists but is empty (no files or subdirectories).
- The PrusaSlicer application bundle is at /Applications/PrusaSlicer-3.0.0-alpha11.app.
- Command exited with code 0; the lua directory contains only . and .. entries.

## Concepts
- PrusaSlicer Lua scripting
- macOS application bundle
- PrusaSlicer 3.0.0-alpha11

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua`
- `/Applications/PrusaSlicer-3.0.0-alpha11.app`

_Importance: 2 · Confidence: 1_
