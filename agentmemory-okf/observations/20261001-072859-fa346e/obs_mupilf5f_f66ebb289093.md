---
type: task
title: Created slicer-automation skill and references file
description: skill_manage create + write_file operations
resource: agentmemory://observation/obs_mupilf5f_f66ebb289093
tags: ["PrusaSlicer Lua plugins", "slicer automation", "skill_manage", "task"]
timestamp: 2026-10-01T12:32:47.089185+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The skill_manage tool created the slicer-automation skill documenting how to extend PrusaSlicer via Lua plugins and CLI, including vendor repo probes, authoring workflow, and sandbox/type boundaries. A dangling-reference lint warning flagged a missing references file, which was then written successfully. Both operations applied without blocking errors.

## Facts
- Skill "slicer-automation" v1.0.0 created by hermes-curator under MIT license
- Skill covers PrusaSlicer Lua plugin authoring, CLI automation, headless slicing, and per-object print settings
- Tags: prusaslicer, slicing, lua, plugins, automation, headless; related skills: 3d-printing, openscad-printable
- Lint warning: dangling reference to missing references/prusaslicer-lua-plugins.md
- references/prusaslicer-lua-plugins.md written successfully; 2 operations applied

## Concepts
- PrusaSlicer Lua plugins
- slicer automation
- skill_manage

## Files
- `references/prusaslicer-lua-plugins.md`

_Importance: 5 · Confidence: 1_
