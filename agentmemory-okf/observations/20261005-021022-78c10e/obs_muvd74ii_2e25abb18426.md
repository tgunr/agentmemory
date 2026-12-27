---
type: CommandRun
title: Test collection fails with ModuleNotFoundError for imgtagplus
description: pytest run via uv in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muvd74ii_2e25abb18426
tags: ["Python module import resolution", "pytest collection error", "ModuleNotFoundError", "uv package execution", "commandrun"]
timestamp: 2026-10-05T14:48:19.093849+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

Running pytest on tests/test_server_images.py failed during collection because the imgtagplus package is not importable from the test working directory. The test module attempts to import imgtagplus.server at line 8, but Python cannot resolve the top-level imgtagplus module, suggesting a missing package installation, incorrect working directory, or missing __init__.py/path configuration.

## Facts
- Command: uv run --with pytest --with httpx --with pytest-asyncio pytest tests/test_server_images.py -p no:cacheprovider
- Error: ModuleNotFoundError: No module named 'imgtagplus' at tests/test_server_images.py line 8 (import imgtagplus.server as server)
- Python interpreter: cpython-3.14.7-macos-aarch64-none via uv
- Exit code: 0; only ERROR collecting section was grepped

## Concepts
- Python module import resolution
- pytest collection error
- ModuleNotFoundError
- uv package execution

## Files
- `tests/test_server_images.py`

_Importance: 5 · Confidence: 1_
