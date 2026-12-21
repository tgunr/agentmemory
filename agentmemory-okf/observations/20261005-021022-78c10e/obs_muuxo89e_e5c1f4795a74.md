---
type: CommandRun
title: pytest failed to spawn under uv in imgtagplus
description: Running uv run pytest -q returned a spawn error
resource: agentmemory://observation/obs_muuxo89e_e5c1f4795a74
tags: ["pytest", "uv", "test runner", "pipeline exit status masking", "commandrun"]
timestamp: 2026-10-05T07:33:43.247429+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

The test command could not start because the pytest executable was not available to uv. The pipeline masked the failure with a zero exit code from tail, so the actual spawn error must be inspected directly.

## Facts
- Command: uv run pytest -q 2>&1 | tail -15
- Workdir: /Users/davec/Desktop/DXF/imgtagplus
- Error: Failed to spawn `pytest`: No such file or directory (os error 2)
- Reported exit_code was 0 because the pipeline's final tail command succeeded

## Concepts
- pytest
- uv
- test runner
- pipeline exit status masking

_Importance: 4 · Confidence: 1_
