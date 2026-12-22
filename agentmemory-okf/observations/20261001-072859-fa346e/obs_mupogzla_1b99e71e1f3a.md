---
type: subagent
title: Skill view: slicer-automation
description: Retrieved skill metadata and usage guidance for PrusaSlicer Lua/CLI automation
resource: agentmemory://observation/obs_mupogzla_1b99e71e1f3a
tags: ["PrusaSlicer Lua plugins", "slicer automation", "CLI slicing", "plugin manifest.json", "subagent"]
timestamp: 2026-10-01T15:17:17.996260+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Viewed the slicer-automation skill, which documents how to extend PrusaSlicer through Lua plugins or CLI automation. It outlines when to use slicer-side scripting versus other skills, where to find authoritative capability documentation in the vendor source tree, and the authoring workflow for Lua plugins including scaffolding, registration, parameter declaration, and sandbox constraints.

## Facts
- Skill name: slicer-automation, version 1.0.0, author hermes-curator, license MIT
- Description: Extend or script PrusaSlicer via Lua plugins or CLI
- Tags: prusaslicer, slicing, lua, plugins, automation, headless
- Related skills: 3d-printing, openscad-printable
- Covers authoring slicer-side extensions; NOT for post-mortem G-code repair (3d-printing) or geometry creation (openscad-printable)
- PrusaSlicer Lua API surface registered in src/slic3r-shared/src/Slic3r/App/Lua/*.cpp with LuaLS doc comments
- Plugin scaffold via `PrusaSlicer plugin init com.example.my-plugin` produces manifest.json + hello.lua
- Plugin directory requires Plugins → Rescan to load; sandbox restricts file reads to plugin's own directory

## Concepts
- PrusaSlicer Lua plugins
- slicer automation
- CLI slicing
- plugin manifest.json

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/*.cpp`
- `resources/lua/*`

_Importance: 5 · Confidence: 1_
