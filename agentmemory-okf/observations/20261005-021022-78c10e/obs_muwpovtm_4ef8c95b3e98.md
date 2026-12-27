---
type: CommandRun
title: imgtagplus server fails with ModuleNotFoundError
description: uv run imgtagplus --start-server --help in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muwpovtm_4ef8c95b3e98
tags: ["Python module import error", "uv run", "virtual environment", "commandrun"]
timestamp: 2026-10-06T13:25:49.206783+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

Attempting to run imgtagplus server help failed because the imgtagplus Python module is not importable in the virtual environment. The traceback shows .venv/bin/imgtagplus cannot import from imgtagplus.cli. The reported exit code 0 is misleading because it comes from head in the pipeline, not from imgtagplus itself.

## Facts
- Command: uv run imgtagplus --start-server --help 2&>1 | head -30
- Error: ModuleNotFoundError: No module named 'imgtagplus' at .venv/bin/imgtagplus line 4 importing imgtagplus.cli
- Exit code 0 is from head pipeline, not the actual command — treat run as FAILED
- Working directory: /Users/davec/Desktop/DXF/imgtagplus
- Need to re-run without pipe to get real exit code

## Concepts
- Python module import error
- uv run
- virtual environment

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/bin/imgtagplus`

_Importance: 5 · Confidence: 1_
