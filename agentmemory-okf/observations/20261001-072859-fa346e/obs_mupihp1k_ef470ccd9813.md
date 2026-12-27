---
type: CommandRun
title: Fetched PrusaSlicer Lua plugin templates; temperature tower 404
description: Terminal command downloaded manifest.json and hello.lua from GitHub
resource: agentmemory://observation/obs_mupihp1k_ef470ccd9813
tags: ["PrusaSlicer Lua plugin", "project.plugin API", "GitHub raw content fetch", "commandrun"]
timestamp: 2026-10-01T12:29:53.285268+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

A terminal command was run to retrieve PrusaSlicer Lua plugin reference files from GitHub. The manifest.json and hello.lua templates were fetched successfully, illustrating the project.plugin API structure for adding embossed text objects. The temperature_tower.lua calibration script could not be found (404), suggesting the path may have changed or been removed from the repository.

## Facts
- Downloaded manifest.json from https://raw.githubusercontent.com/prusa3d/PrusaSlicer/master/resources/lua_template/project.plugin/manifest.json
- Downloaded hello.lua from the same project.plugin directory; it defines a project.plugin with execute() using api.project:add_object and api.emboss_text
- Request for temperature_tower.lua returned HTTP 404 Not Found
- manifest.json declares required_apis.project.plugin version 1.0.0 with template placeholders for id, name, author, description, license
- Command exit code was 0 with no error

## Concepts
- PrusaSlicer Lua plugin
- project.plugin API
- GitHub raw content fetch

## Files
- `manifest.json`
- `hello.lua`
- `temperature_tower.lua`

_Importance: 3 · Confidence: 1_
