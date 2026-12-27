---
type: CommandRun
title: pytest fails with ModuleNotFoundError for imgtagplus
description: Ran .venv/bin/pytest in imgtagplus-fork project
resource: agentmemory://observation/obs_mupxb4kh_7c9c6bd4344f
tags: ["Python module import", "pytest", "ModuleNotFoundError", "仮想環境", "virtual environment", "commandrun"]
timestamp: 2026-10-01T19:24:41.049595+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 5
confidence: 1
---
# Summary

Running pytest in the imgtagplus-fork project failed during test collection because the imgtagplus package is not importable in the active virtual environment. The test_app_runtime.py module cannot resolve the import from imgtagplus.app, blocking all tests in that file. The package likely needs to be installed in editable mode (pip install -e .) or the PYTHONPATH needs adjustment.

## Facts
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- Command: .venv/bin/pytest -q piped through grep for errors
- Failing test module: tests/test_app_runtime.py
- Error type: ModuleNotFoundError: No module named 'imgtagplus'
- Failed import: from imgtagplus.app import _format_runtime, run
- Error occurred during test collection, not test execution

## Concepts
- Python module import
- pytest
- ModuleNotFoundError
- 仮想環境
- virtual environment

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_app_runtime.py`

_Importance: 5 · Confidence: 1_
