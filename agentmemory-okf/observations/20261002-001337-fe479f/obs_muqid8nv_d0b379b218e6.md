---
type: CommandRun
title: Project structure and code size inventory
description: Listed imgtagplus, tests, docs directories and counted Python source lines
resource: agentmemory://observation/obs_muqid8nv_d0b379b218e6
tags: ["Python project structure", "codebase inventory", "DXF image tagging", "commandrun"]
timestamp: 2026-10-02T05:14:11.607898+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 3
confidence: 1
---
# Summary

A terminal command inventoried the project structure, listing imgtagplus modules, tests, docs, and fixtures, then counted lines in all imgtagplus Python files. The output reveals a medium-sized Python codebase (4338 lines) organized around a server, tagger, TUI, converter, and metadata modules, with corresponding test coverage and documentation.

## Facts
- Command run in /Users/davec/Desktop/DXF/imgtagplus-fork
- imgtagplus package contains 14 Python modules plus sandbox/ and static/ directories
- Largest modules: server.py (776 lines), tags.py (682 lines), tui.py (473 lines), app.py (373 lines)
- Total line count across imgtagplus Python files: 4338 lines
- Docs directory contains API.md, ARCHITECTURE.md, MODELS.md, OPERATIONS.md
- Tests directory contains 12 test modules covering app, CLI, converter, metadata, profiler, scanner, server, tagger, tag CRUD, tagger cache, and VLM
- Test fixtures include 2-lines.dxf and generated-part.dxf
- Exit code 0, no errors

## Concepts
- Python project structure
- codebase inventory
- DXF image tagging

## Files
- `imgtagplus/`
- `tests/`
- `docs/`
- `tests/fixtures/`

_Importance: 3 · Confidence: 1_
