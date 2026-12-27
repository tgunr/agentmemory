---
type: CommandRun
title: Terminal listing of DXF project directories
description: Inspection of workspace, fork, and classifier directories under /Users/davec/Desktop/DXF
resource: agentmemory://observation/obs_muptrrx0_172869bf385e
tags: ["project directory structure", "Python project", "kanban workspace", "terminal inspection", "commandrun"]
timestamp: 2026-10-01T17:45:39.344299+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to inspect project directories under /Users/davec/Desktop/DXF, printing pwd, kanban environment variables, and directory listings. The current directory is the imgtagplus-fork fork while the kanban workspace variable points to the original imgtagplus directory. Both contain Python project structures with source, tests, docs, and build artifacts; the fork additionally includes category configuration/taxonomy docs and a .venv environment.

## Facts
- Current working directory is /Users/davec/Desktop/DXF/imgtagplus-fork
- HERMES_KANBAN_TASK is empty/unset
- HERMES_KANBAN_WORKSPACE is /Users/davec/Desktop/DXF/imgtagplus
- imgtagplus directory contains a Python package (imgtagplus/), tests/, docs/, build artifacts, node_modules, and dated log files
- imgtagplus-fork directory contains BASELINE.md, CATEGORY_CONFIG.yaml, CATEGORY_TAXONOMY.md, SPEC.md, README.md, and a .venv virtual environment
- Listing of /Users/davec/Desktop/DXF/image-classifier was truncated in the output

## Concepts
- project directory structure
- Python project
- kanban workspace
- terminal inspection

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`
- `/Users/davec/Desktop/DXF/imgtagplus-fork`
- `/Users/davec/Desktop/DXF/image-classifier`

_Importance: 3 · Confidence: 1_
