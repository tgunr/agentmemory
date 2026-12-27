---
type: CommandRun
title: Inspect imgtagplus-fork repo and AGENTS.md
description: Listed project directory contents and checked for agent instruction files
resource: agentmemory://observation/obs_muwdrie1_3cb301a7b940
tags: ["Python project", "repository layout", "agent instructions", "commandrun"]
timestamp: 2026-10-06T07:51:56.375750+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 2
confidence: 1
---
# Summary

The terminal command listed the imgtagplus-fork repository contents and attempted to locate AGENTS.md instructions. No agent-specific instruction file exists in the project or its parent directory, so any future task must rely on the repository's own documentation.

## Facts
- Repository root is /Users/davec/Desktop/DXF/imgtagplus-fork/
- Contains Python package directory imgtagplus/ plus .git, .venv, .pytest_cache, build/, docs/, and __pycache__
- Project files include README.md, SPEC.md, BASELINE.md, CHANGELOG.md, CATEGORY_CONFIG.yaml, CATEGORY_TAXONOMY.md, CONTRIBUTING.md, and .github
- Several large imgtagplus_*.log files dated 2026-10-01 exist (up to ~531KB)
- AGENTS.md was not found at either /Users/davec/Desktop/DXF/imgtagplus-fork/AGENTS.md or /Users/davec/Desktop/DXF/AGENTS.md
- Command exited with code 1 solely because of the missing AGENTS.md paths

## Concepts
- Python project
- repository layout
- agent instructions

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/AGENTS.md`
- `/Users/davec/Desktop/DXF/AGENTS.md`

_Importance: 2 · Confidence: 1_
