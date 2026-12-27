---
type: CommandRun
title: Listed imgtagplus fork repo structure and git history
description: Terminal ls and git log on imgtagplus-fork
resource: agentmemory://observation/obs_mupu5zzk_141eb7cd0707
tags: ["Python package structure", "git commit history", "CLI/TUI application", "CNC/laser asset tagging", "commandrun"]
timestamp: 2026-10-01T17:56:42.988758+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

The agent listed the contents of the imgtagplus package directory and the fork repository root, then viewed the last 8 git commits. This established the project structure—a Python CLI/tagging application with TUI, server, scanner, and tagger modules—and recent development focused on category taxonomy for CNC/laser assets plus dependency maintenance.

## Facts
- imgtagplus package contains: __init__.py, __main__.py, app.py, cli.py, logger.py, metadata.py, monitor.py, profiler.py, scanner.py, server.py, tagger.py, tags.py, tui.py, tui.tcss, vlm.py, plus sandbox/ and static/ directories
- Repo root contains SPEC.md, CATEGORY_TAXONOMY.md, CATEGORY_CONFIG.yaml, BASELINE.md, CHANGELOG.md, README.md, pyproject.toml, setup.sh, requirements.txt, requirements-dev.txt, requirements-full.txt, requirements-clip.txt, package.json, package-lock.json, tests/, docs/, build/, node_modules/, test_image.jpg, test_image.xmp
- Latest commit 2f735fc: "design: category taxonomy and editable-tag contract for CNC/laser assets"
- Git history includes dependency bumps (transformers 4.44.2→5.5.0, shadcn 4.0.5→4.1.2) and fix for terminal scroll, stop button, job outcome routing, Florence compat

## Concepts
- Python package structure
- git commit history
- CLI/TUI application
- CNC/laser asset tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/`

_Importance: 3 · Confidence: 1_
