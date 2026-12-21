---
type: Error
title: Skill creation rejected: dxf-colorize description too long
description: skill_manage create operation rolled back
resource: agentmemory://observation/obs_muix3jdl_c7d5628a1dda
tags: ["skill management", "system prompt budget", "dxf-colorize CLI", "DXF colorization", "error"]
timestamp: 2026-09-26T21:44:23.766301+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 5
confidence: 1
---
# Summary

A skill_manage create operation for 'dxf-colorize' was rejected because its YAML description exceeded the 60-character limit for system-prompt skills. The entire batch was rolled back. The skill body contains detailed documentation about a DXF recoloring CLI supporting unique, palette, size, gradient, and random coloring modes with adjacency-aware palette coloring and non-destructive output files.

## Facts
- skill_manage create on skill 'dxf-colorize' failed
- Description field was 154 characters, exceeding the 60-character system-prompt budget
- New skill descriptions must be one sentence, trigger first, end with a period
- Skill index truncates long descriptions to 57 chars + "...", destroying routing signal
- Batch aborted, all touched skills rolled back
- dxf-colorize is a Python CLI (ezdxf, matplotlib, numpy, pillow) at /Users/davec/usr/bin/dxf-colorize, symlinked ~/bin/dxf-colorize
- Tool non-destructively colorizes DXF per shape, outputs _colorized.dxf, _print.png/.pdf, _preview.png

## Concepts
- skill management
- system prompt budget
- dxf-colorize CLI
- DXF colorization

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 5 · Confidence: 1_
