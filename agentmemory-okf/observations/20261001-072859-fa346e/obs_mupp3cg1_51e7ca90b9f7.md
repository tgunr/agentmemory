---
type: CommandRun
title: Symlinked PrusaSlicer plugin into dev lua directory
description: Created com.davec.probe symlink and verified with ls -la
resource: agentmemory://observation/obs_mupp3cg1_51e7ca90b9f7
tags: ["symbolic link", "PrusaSlicer plugin", "lua plugin directory", "commandrun"]
timestamp: 2026-10-01T15:34:41.084604+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The user created a symbolic link from the local com.davec.probe plugin directory into PrusaSlicer's dev lua support folder, then listed the directory to confirm the link. This allows the development version of the plugin to be loaded by PrusaSlicer.

## Facts
- Command created symbolic link com.davec.probe -> /Users/davec/src/prusaslicer-plugins/com.davec.probe
- Symlink located in /Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/
- Exit code 0, operation succeeded

## Concepts
- symbolic link
- PrusaSlicer plugin
- lua plugin directory

## Files
- `/Users/davec/src/prusaslicer-plugins/com.davec.probe`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.probe`

_Importance: 5 · Confidence: 1_
