---
type: CommandRun
title: pytest run fails with PermissionError in test_server_origin.py
description: Ran test suite in /Users/davec/Desktop/DXF/imgtagplus using project venv
resource: agentmemory://observation/obs_muol4wcw_28eb0209e428
tags: ["pytest", "PermissionError", "os.getcwd()", "macOS sandbox permissions", "virtual environment", "commandrun"]
timestamp: 2026-09-30T20:56:08.909019+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 5
confidence: 1
---
# Summary

The agent attempted to run the imgtagplus test suite with pytest. The test file tests/test_server_origin.py was discovered, but execution aborted with a PermissionError when calling os.getcwd(), indicating a possible macOS sandbox or directory access restriction. Despite the error, the terminal command returned exit code 0 because stderr was piped through tail.

## Facts
- Executed pytest on tests/ directory using /tmp/imgtagplus-venv/bin/python from /Users/davec/Desktop/DXF/imgtagplus
- Test file tests/test_server_origin.py exists in the project
- pytest failed with PermissionError: [Errno 1] Operation not permitted at os.getcwd() in test_server_origin.py
- Terminal command reported exit_code 0 despite the error, likely because output was piped through tail

## Concepts
- pytest
- PermissionError
- os.getcwd()
- macOS sandbox permissions
- virtual environment

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_server_origin.py`

_Importance: 5 · Confidence: 1_
