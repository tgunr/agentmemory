---
type: discovery
title: Viewed slicer-automation skill definition
description: PrusaSlicer automation via Lua plugins or CLI
resource: agentmemory://observation/obs_mupr0vod_14474e0664d2
tags: ["PrusaSlicer", "Lua plugins", "CLI automation", "slicer API", "macro language", "discovery"]
timestamp: 2026-10-01T16:28:45.275984+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The agent invoked skill_view for "slicer-automation" and received the full skill document describing how to extend or script PrusaSlicer via Lua plugins or CLI. The document covers when to use slicer-side scripting versus pre-generated STLs, where to find authoritative capability information in the upstream repo (doc/, resources/, Lua binding source, shipped built-ins), and authoring pitfalls such as unstable preview APIs and JS-heavy documentation sites.

## Facts
- Skill name: slicer-automation, version 1.0.0, author: hermes-curator, license: MIT
- Tags: prusaslicer, slicing, lua, plugins, automation, headless
- Related skills: 3d-printing, openscad-printable
- Lua API binding source: src/slic3r-shared/src/Slic3r/App/Lua/*.cpp; LuaLS doc comments are the generated API reference
- Shipped Lua built-ins live in resources/lua/* and are canonical worked examples
- Macro language handles per-layer fan curves, adaptive retraction, toolchange wipes — distinct from plugins
- NOT for post-mortem G-code repair (3d-printing/scripts/gcode_resume.py) or geometry building (openscad-printable)

## Concepts
- PrusaSlicer
- Lua plugins
- CLI automation
- slicer API
- macro language

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/*.cpp`
- `resources/lua/*`
- `doc/`
- `resources/`

_Importance: 5 · Confidence: 1_
