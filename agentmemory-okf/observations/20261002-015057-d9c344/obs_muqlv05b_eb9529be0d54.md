---
type: CommandRun
title: Inspect imgtagplus repo state and module/test layout
description: Read-only git status, recent log, and directory listing in imgtagplus-fork
resource: agentmemory://observation/obs_muqlv05b_eb9529be0d54
tags: ["DXF image tagging", "tag CRUD", "feedback persistence", "SVG/DXF rasterization", "VLM tagging", "Python CLI/server/TUI", "pytest test suite", "commandrun"]
timestamp: 2026-10-02T06:51:59.228777+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 3
confidence: 1
---
# Summary

A read-only inspection confirmed a clean worktree and recent work on tag CRUD/feedback persistence and vector asset tagging via on-the-fly rasterization. The package and test layout include core app, scanner, conversion, metadata, server, tagging, and VLM modules plus focused tag and persistence tests. This provides a baseline for continuing modifications.

## Facts
- Command ran in /Users/davec/Desktop/DXF/imgtagplus-fork with git status --short, git log --oneline -5, and ls imgtagplus/ tests/; exit_code was 0 and error was null.
- git status --short printed no short-status entries, indicating a clean working tree at this snapshot.
- Latest commit is 34fec06 fix(feedback): keep user-confirmed tags at top precedence on rescan; add classification docs.
- Commit 44d8d12 fix(tags): repair tag CRUD + feedback persistence and add its test suite.
- Commit d2bf600 is wip: checkpoint tag-CRUD/persistence work + in-flight sibling changes.
- Commit 2fb81c2 feat(vector): tag SVG/DXF drawings via on-the-fly rasterization.
- Commit 2f735fc design: category taxonomy and editable-tag contract for CNC/laser assets.
- imgtagplus/ contains app.py, cli.py, converter.py, metadata.py, scanner.py, server.py, tagger.py, tags.py, tui.py, vlm.py, plus __init__.py, __main__.py, logger.py, monitor.py, profiler.py, tui.tcss, sandbox, static, and __pycache__.
- tests/ contains conftest.py, fixtures, test_app_runtime.py, test_cli.py, test_converter.py, test_metadata.py, test_profiler.py, test_scanner.py, test_server_browse.py, test_server_images.py, test_server_tagging.py, test_tag_crud.py, test_tagger_cache.py, test_vlm.py, and __pycache__.

## Concepts
- DXF image tagging
- tag CRUD
- feedback persistence
- SVG/DXF rasterization
- VLM tagging
- Python CLI/server/TUI
- pytest test suite

## Files
- `imgtagplus/app.py`
- `imgtagplus/cli.py`
- `imgtagplus/converter.py`
- `imgtagplus/metadata.py`
- `imgtagplus/scanner.py`
- `imgtagplus/server.py`
- `imgtagplus/tagger.py`
- `imgtagplus/tags.py`
- `imgtagplus/tui.py`
- `imgtagplus/vlm.py`
- `tests/test_tag_crud.py`
- `tests/test_server_tagging.py`
- `tests/test_tagger_cache.py`

_Importance: 3 · Confidence: 1_
