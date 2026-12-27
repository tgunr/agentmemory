---
type: CommandRun
title: Installed PrusaSlicer multiboard plugin symlink
description: Linked com.davec.multiboard into PrusaSlicer3-dev lua directory
resource: agentmemory://observation/obs_muppigcd_4bf91dd4fbfc
tags: ["PrusaSlicer plugin", "symlink", "manifest.json", "commandrun"]
timestamp: 2026-10-01T15:46:25.975819+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The agent set up the com.davec.multiboard PrusaSlicer plugin by removing an old probe symlink and creating a new symlink from the PrusaSlicer3-dev lua directory to the local plugin source. It verified the manifest.json is reachable through the symlink, confirming the plugin is correctly installed for development.

## Facts
- Removed existing com.davec.probe entry from PrusaSlicer3-dev lua directory
- Created symlink com.davec.multiboard -> /Users/davec/src/prusaslicer-plugins/com.davec.multiboard
- Manifest at symlinked path is reachable; id is com.davec.multiboard
- Command exited with code 0

## Concepts
- PrusaSlicer plugin
- symlink
- manifest.json

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/lua/com.davec.multiboard`
- `/Users/davec/src/prusaslicer-plugins/com.davec.multiboard/manifest.json`

_Importance: 5 · Confidence: 1_
