---
type: CommandRun
title: pytest collection fails: imgtagplus module not found
description: Running tests in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muvd5ujs_55ea1670d566
tags: ["Python package import / ModuleNotFoundError", "pytest test collection", "uv run with dependencies", "editable install", "commandrun"]
timestamp: 2026-10-05T14:47:19.465415+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

Running pytest in the imgtagplus project failed at collection time because the imgtagplus package is not importable in the test environment. Multiple test modules raise ModuleNotFoundError when importing imgtagplus.app, imgtagplus.cli, and imgtagplus.metadata. The package likely needs an editable install (uv pip install -e .) before tests can run.

## Facts
- Command: uv run --with pytest --with httpx --with pytest-asyncio pytest -p no:cacheprovider
- Workdir: /Users/davec/Desktop/DXF/imgtagplus
- ERROR: ModuleNotFoundError: No module named 'imgtagplus' during test collection
- Affected test files: tests/test_app_runtime.py, tests/test_cli.py, tests/test_metadata.py, tests/test_profiler.py
- Failing imports: from imgtagplus.app import _format_runtime, run; import imgtagplus.cli as cli; from imgtagplus.metadata import ...
- Exit code: 0 (grep/head pipeline), no tool error reported

## Concepts
- Python package import / ModuleNotFoundError
- pytest test collection
- uv run with dependencies
- editable install

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_app_runtime.py`
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_cli.py`
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_metadata.py`
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_profiler.py`

_Importance: 5 · Confidence: 1_
