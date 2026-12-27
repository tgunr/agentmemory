---
type: CommandRun
title: Inspect Lua ProjectApi emboss_svg binding and locate emboss source files
description: Shows Lua API registration for emboss_svg and finds Emboss *.cpp files under src
resource: agentmemory://observation/obs_mupoxy3w_b3b122b2529c
tags: ["Lua API binding", "SVG emboss", "Emboss pipeline", "commandrun"]
timestamp: 2026-10-01T15:30:29.225610+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

Explored the Lua ProjectApi bindings to confirm how emboss_svg is exposed to scripts, and enumerated the emboss-related C++ source files to identify where SVG embossing logic lives.

## Facts
- File: src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp (lines 985-1010)
- Lua API `api.emboss_svg(path, depth)` is registered, calling emboss_svg(lua, path, depth); documented to emboss an SVG file into a mesh
- Lua API `api.load_stl(path)` registered calling load_stl(lua, path)
- Lua API `api.fonts()` returns m_font_manager.get_fonts(); api.get_default_font() returns Domain::FontDescriptor
- Emboss implementation files found under src/slic3r-shared/src/Slic3r: App/Scene/EmbossCreate.cpp and Biz/Emboss/* (TextLines, NSVGUtils, EmbossJob, stbtt_FlattenCurves, ShapeProvider, SvgShapeProvider, TextPresetManager, Emboss, TextShapeProvider)

## Concepts
- Lua API binding
- SVG emboss
- Emboss pipeline

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`
- `src/slic3r-shared/src/Slic3r/App/Scene/EmbossCreate.cpp`
- `src/slic3r-shared/src/Slic3r/Biz/Emboss/SvgShapeProvider.cpp`
- `src/slic3r-shared/src/Slic3r/Biz/Emboss/Emboss.cpp`

_Importance: 3 · Confidence: 1_
