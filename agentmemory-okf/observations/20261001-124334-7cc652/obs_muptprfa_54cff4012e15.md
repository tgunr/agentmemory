---
type: CommandRun
title: Explored imgtagplus-fork project structure and Python line counts
description: Ran ls, find, and wc -l on /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muptprfa_54cff4012e15
tags: ["Python project structure", "image tagging", "VLM (vision language model)", "CLI", "TUI", "commandrun"]
timestamp: 2026-10-01T17:44:05.395098+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Listed the imgtagplus-fork directory, found all Python files excluding node_modules/.git/.venv, and counted lines per file. The project is a Python image tagging application with VLM support, CLI, TUI, server, scanner, and metadata modules, plus a test suite and build directory.

## Facts
- Project root: /Users/davec/Desktop/DXF/imgtagplus-fork
- Source package: ./imgtagplus/ with modules tags.py (165), scanner.py (72), server.py (580), metadata.py (148), monitor.py (114), logger.py (59), vlm.py (347), cli.py (462), tagger.py (340), tui.py (491), app.py (272), profiler.py (114), __init__.py (3), __main__.py (6)
- Test files in ./tests/ including test_scanner.py, test_app_runtime.py, test_metadata.py, test_server_browse.py, test_tagger_cache.py, test_server_tagging.py, test_profiler.py, test_vlm.py, test_server_images.py, test_cli.py, conftest.py
- Build artifact copy exists at ./build/lib/imgtagplus/
- Total Python lines across source, tests, and build: 5991
- Project includes documentation (SPEC.md, README.md, CHANGELOG.md, BASELINE.md, CATEGORY_TAXONOMY.md, CATEGORY_CONFIG.yaml) and config (pyproject.toml, requirements*.txt)

## Concepts
- Python project structure
- image tagging
- VLM (vision language model)
- CLI
- TUI

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`
- `./imgtagplus/server.py`
- `./imgtagplus/cli.py`
- `./imgtagplus/tui.py`
- `./imgtagplus/tagger.py`
- `./imgtagplus/vlm.py`
- `./imgtagplus/app.py`
- `./imgtagplus/metadata.py`
- `./imgtagplus/profiler.py`
- `./imgtagplus/tags.py`
- `./imgtagplus/scanner.py`
- `./imgtagplus/monitor.py`
- `./imgtagplus/logger.py`
- `./tests/test_cli.py`
- `./build/lib/imgtagplus`

_Importance: 3 · Confidence: 1_
