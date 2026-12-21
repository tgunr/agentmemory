---
type: CommandRun
title: pytest run: two sandbox browse tests failed
description: uv run pytest on tests/test_server_browse.py and tests/test_cli.py
resource: agentmemory://observation/obs_muuxothl_c1383fdd59c9
tags: ["pytest", "sandbox path validation", "directory listing", "commandrun"]
timestamp: 2026-10-05T07:34:10.758725+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

The test run showed two failing server browse tests, both involving directory handling inside a sandbox. Because the command was piped through grep and tail, the reported exit code is unreliable; rerun the pytest command without the pipe to obtain the true status and full failure details.

## Facts
- Command run: uv run --with pytest --with httpx pytest tests/test_server_browse.py tests/test_cli.py -q -p no:cacheprovider, workdir /Users/davec/Desktop/DXF/imgtagplus.
- Two failures: tests/test_server_browse.py::test_browse_directory_rejects_path_outside_sandbox and tests/test_server_browse.py::test_browse_directory_lists_child_directories_in_sandbox.
- Reported exit_code 0 is from the trailing grep/tail pipeline, not the pytest command; the run must be treated as failed until verified without the pipe.

## Concepts
- pytest
- sandbox path validation
- directory listing

## Files
- `tests/test_server_browse.py`
- `tests/test_cli.py`

_Importance: 5 · Confidence: 1_
