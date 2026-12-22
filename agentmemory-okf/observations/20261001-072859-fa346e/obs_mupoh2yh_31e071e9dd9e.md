---
type: Search
title: PrusaSlicer 3.x Lua plugin API reference viewed
description: references/prusaslicer-lua-plugins.md
resource: agentmemory://observation/obs_mupoh2yh_31e071e9dd9e
tags: ["PrusaSlicer Lua plugin API", "project.plugin", "manifest.json", "sandboxed plugins", "search"]
timestamp: 2026-10-01T15:17:22.358310+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

The skill_view command retrieved the PrusaSlicer Lua plugin API reference from references/prusaslicer-lua-plugins.md, documenting the experimental 1.0.0 API including bundle layout, manifest validation rules, per-script globals, api module functions, sandbox restrictions, and CLI commands. This reference defines how plugins generate objects and settings within PrusaSlicer 3.x.

## Facts
- PrusaSlicer Lua plugin API version 1.0.0, announced as sandboxed and experimental
- API reference generated from LuaLS doc comments in src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp; upstream spec doc/Plugin_API.md in prusa3d/PrusaSlicer
- Plugin bundle is a directory named after its ID containing manifest.json plus one or more .lua files
- manifest.json fields: id (reverse-DNS [a-zA-Z0-9.-_]+), name, version, min_slicer_version, author (must match [a-zA-Z0-9.-_]+, an error), license (SPDX), description, category, web, repo, required_apis {project.plugin: "1.0.0"}
- Only one plugin type exists: project.plugin, which generates objects/settings rather than manipulating existing plate objects
- Per-script globals: info table (id, type, title, menu, params array) and execute(opts) function; param types string, float, int, bool
- api module groups: Project, Primitives, Import, Fonts, Bed→presets, ConfigBox, Mesh, Types; VolumeType values Solid, Negative, Modifier, SupportBlocker, SupportEnforcer
- Sandbox limits: no io or os; emboss_svg, load_stl, and require resolve only inside plugin's own directory; reading config/asset elsewhere silently fails
- CLI commands: PrusaSlicer plugin init, keygen, sign; init is interactive or flag-driven with live validation and --force to overwrite

## Concepts
- PrusaSlicer Lua plugin API
- project.plugin
- manifest.json
- sandboxed plugins

## Files
- `references/prusaslicer-lua-plugins.md`

_Importance: 3 · Confidence: 1_
