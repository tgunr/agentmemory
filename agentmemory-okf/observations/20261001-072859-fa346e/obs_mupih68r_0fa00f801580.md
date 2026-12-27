---
type: CommandRun
title: GitHub API query for PrusaSlicer Lua and doc contents
description: Ran curl against GitHub API for PrusaSlicer repo to list App directory Lua files and doc directory contents
resource: agentmemory://observation/obs_mupih68r_0fa00f801580
tags: ["PrusaSlicer", "Lua scripting", "Plugin API", "GitHub API", "Lua スクリプティング", "commandrun"]
timestamp: 2026-10-01T12:29:28.919924+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

A terminal command queried the GitHub API for the prusa3d/PrusaSlicer repository to inspect Lua-related files in the App source directory and the documentation directory structure. The results confirm the presence of Lua scripting support and reveal key documentation files including Plugin_API.md, which is relevant for understanding the slicer's plugin and scripting interface.

## Facts
- Command used GitHub API to list contents of src/slic3r-shared/src/Slic3r/App, filtering for names containing "Lua"
- Command also listed contents of the doc directory via GitHub API
- App directory contains a "Lua" entry
- Doc directory contains: 3mf-import-matrix.md, Build.md, CodeStyle.md, Doxygen.md, Localization_guide.md, Plugin_API.md, images, preset-updater-manual-test.md
- Command exited with code 0 and no error

## Concepts
- PrusaSlicer
- Lua scripting
- Plugin API
- GitHub API
- Lua スクリプティング

_Importance: 3 · Confidence: 1_
