---
type: CommandRun
title: pytest fails due to broken virtualenv interpreter path
description: Running tests in /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muwg45rt_b82fafb7e1bc
tags: ["virtual environment shebang path", "broken Python interpreter", "pytest test execution", "commandrun"]
timestamp: 2026-10-06T08:57:45.782072+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 5
confidence: 1
---
# Summary

The user attempted to run pytest tests in the imgtagplus project, but the virtual environment's pytest script has a shebang pointing to a non-existent Python interpreter at the old path imgtagplus-fork/.venv/bin/python. This indicates the project directory was renamed or copied without recreating the virtual environment, so the tests could not run.

## Facts
- Command attempted: .venv/bin/pytest tests/test_metadata.py tests/test_app_runtime.py -q
- Error: bad interpreter: /Users/davec/Desktop/DXF/imgtagplus-fork/.venv/bin/python: No such file or directory
- The pytest shebang references the old project directory name imgtagplus-fork instead of imgtagplus
- Exit code was 0 despite the error, likely because the tail pipeline masked the failure
- Tests did not execute because the Python interpreter at the shebang path is missing

## Concepts
- virtual environment shebang path
- broken Python interpreter
- pytest test execution

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/.venv/bin/pytest`

_Importance: 5 · Confidence: 1_
