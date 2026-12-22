---
type: file_write
title: PrusaSlicer macro language reference written
description: references/prusaslicer-macro-language.md plus 4 patch operations
resource: agentmemory://observation/obs_mupohr3k_a1446bf8b8c0
tags: ["PrusaSlicer macro language", "Lua plugin API", "G-code bridge", "placeholder parser", "custom G-code fields", "file_write"]
timestamp: 2026-10-01T15:17:53.645343+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Documentation on the PrusaSlicer macro language and the Lua-to-G-code bridge was written to references/prusaslicer-macro-language.md. The document explains that Lua-inserted custom G-code bypasses macro expansion, while print-profile G-code fields are macro-processed, and lists syntax, built-ins, and the PrusaSlicer 2.x compatibility gate for state-exchange features. Four additional patch operations were applied alongside the file write.

## Facts
- File references/prusaslicer-macro-language.md written by skill_manage (slicer-automation)
- Macro language is PrusaSlicer's expression parser running at slice time, distinct from Lua project.plugin which runs at project-authoring time
- G-code inserted from Lua via api.project:insert_layer_custom_gcode is NOT macro-processed; ProjectApi.cpp hardcodes Type::Custom, so {layer_num} appears literally
- Working bridge: write macros into print-profile custom-G-code fields (layer_gcode, before_layer_gcode, start_gcode, end_gcode, toolchange, filament-change) which are passed through placeholder_parser_process
- Compatibility gate: 3MF files using macro variables / state-exchange features fail to slice on PrusaSlicer 2.x
- 5 operations applied successfully: 1 write_file and 4 patches

## Concepts
- PrusaSlicer macro language
- Lua plugin API
- G-code bridge
- placeholder parser
- custom G-code fields

## Files
- `references/prusaslicer-macro-language.md`

_Importance: 5 · Confidence: 1_
