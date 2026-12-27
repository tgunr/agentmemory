---
type: decision
title: Separator route decided: keep Cura post-processor, PrusaSlicer plugin only for baseplate generator
description: User chose option 3 among four separator approaches
resource: agentmemory://observation/obs_muprqu5k_2b116a6908c1
tags: ["Cura post-processor", "PrusaSlicer plugin", "separator layer", "baseplate generator", "decision"]
timestamp: 2026-10-01T16:48:56.356571+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 7
confidence: 1
---
# Summary

The user resolved the separator approach by keeping the existing Cura post-processor (MultiboardGapFill.py), which already auto-detects and inserts a real geometric layer. The PrusaSlicer Lua plugin will be limited to the small baseplate generator only, avoiding the plugin API's inability to read existing objects and macros' inability to detect object starts.

## Facts
- User selected: keep Cura post-processor (MultiboardGapFill.py) for separators since it auto-detects and inserts a real geometric layer
- PrusaSlicer plugin scope narrowed to only the small baseplate generator
- Plugin API cannot read existing objects; macros cannot detect object starts — both constraints drove the decision
- Rejected alternatives: thin plate object added manually, slice-time G-code macro, in-tree C++ separator feature

## Concepts
- Cura post-processor
- PrusaSlicer plugin
- separator layer
- baseplate generator

## Files
- `MultiboardGapFill.py`

_Importance: 7 · Confidence: 1_
