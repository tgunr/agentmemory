---
type: CommandRun
title: Pytest collection fails due to resource deadlock reading conftest
description: Ran pytest on image, browse, and tagging tests in img tagging project
resource: agentmemory://observation/obs_mwzahyo4_708bc278378e
tags: ["pytest", "conftest collection", "ImportError", "pathlib resource deadlock", "uv Python management", "commandrun"]
timestamp: 2026-11-27T18:03:15.268428+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

A pytest run targeting image, browse, and tagging tests failed during conftest collection. The failure is an OSError resource deadlock (errno 11) while pathlib reads bytes, surfacing as an ImportError when loading tests/conftest.py. The terminal tool itself returned success (exit code 0), so the test suite did not execute.

## Facts
- Command: .venv/bin/python -m pytest tests/test_server_images.py tests/test_server_browse.py tests/test_server_tagging.py -q 2>&1 | tail -25
- Working directory: /Users/davec/Desktop/DXF/imgtagplus
- Python interpreter: cpython-3.14.7-macos-aarch64-none managed by uv
- Error: ImportError loading conftest '/Users/davec/Desktop/DXF/imgtagplus/tests/conftest.py'; OSError [Errno 11] Resource deadlock avoided in pathlib/__init__.py:778 read_bytes
- Tool call duration: 630 ms; exit code 0; tool status ok but pytest collection failed

## Concepts
- pytest
- conftest collection
- ImportError
- pathlib resource deadlock
- uv Python management

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/conftest.py`
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_server_images.py`
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_server_browse.py`
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_server_tagging.py`

_Importance: 5 · Confidence: 1_
