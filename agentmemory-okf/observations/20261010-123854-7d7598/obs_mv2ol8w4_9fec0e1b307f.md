---
type: discovery
title: Skill View: slicer-automation
description: Capabilities for PrusaSlicer extension and automation
resource: agentmemory://observation/obs_mv2ol8w4_9fec0e1b307f
tags: ["PrusaSlicer Lua API", "slicer automation", "headless slicing", "git sparse-checkout", "Lua plugins", "discovery"]
timestamp: 2026-10-10T17:41:36.960795+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

The user viewed the 'slicer-automation' skill definition. This skill provides guidance on using Lua and CLI to automate PrusaSlicer, specifically highlighting how to find the real API documentation within the source code rather than relying on marketing documentation.

## Facts
- Skill covers extending/scripting PrusaSlicer via Lua plugins or CLI.
- Distinguishes between Lua plugins (geometry/settings) and Macro language (per-layer behavior).
- Authoritative API documentation for PrusaSlicer Lua is found in source comments: src/slic3r-shared/src/Slic3r/App/Lua/*.cpp.
- Recommends using git sparse-checkout for deep symbol/grep searches in large repos.

## Concepts
- PrusaSlicer Lua API
- slicer automation
- headless slicing
- git sparse-checkout
- Lua plugins

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/*.cpp`
- `resources/lua/*`

_Importance: 5 · Confidence: 1_
