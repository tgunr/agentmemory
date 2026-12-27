---
type: discovery
title: slicer-automation skill documentation retrieved
description: skill_view for PrusaSlicer Lua/CLI automation skill
resource: agentmemory://observation/obs_mupqlxax_ad7a288e9a52
tags: ["PrusaSlicer Lua API", "slicer automation", "headless slicing", "3D printing", "discovery"]
timestamp: 2026-10-01T16:17:07.544035+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the slicer-automation skill documentation, which describes extending PrusaSlicer through Lua plugins or CLI for headless slicing, per-object setting changes, and in-slicer geometry generation. It advises consulting the upstream source tree (doc/, resources/, Lua binding source) rather than marketing pages, and lists pitfalls including unstable preview APIs and JS-rendered doc sites that extract empty.

## Facts
- Skill name: slicer-automation, version 1.0.0, author hermes-curator, license MIT
- Description: Extend or script PrusaSlicer via Lua plugins or CLI
- Tags: prusaslicer, slicing, lua, plugins, automation, headless
- Related skills: 3d-printing, openscad-printable
- Lua API bindings live in src/slic3r-shared/src/Slic3r/App/Lua/*.cpp; LuaLS doc comments are the generated API reference
- Built-in worked examples are in resources/lua/*
- Macro language (per-layer fan curves, adaptive retraction, toolchange wipes) is separate from plugins; see references/prusaslicer-macro-language.md
- Not for post-mortem G-code repair (3d-printing/scripts/gcode_resume.py) or geometry creation (openscad-printable)

## Concepts
- PrusaSlicer Lua API
- slicer automation
- headless slicing
- 3D printing

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/*.cpp`
- `resources/lua/*`
- `references/prusaslicer-macro-language.md`

_Importance: 4 · Confidence: 1_
