---
type: file_edit
title: Removed conditional env var setup in cli.py
description: Patch applied to /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py
resource: agentmemory://observation/obs_mupungo7_03118d7f2880
tags: ["environment variables", "subprocess", "CLI", "Python", "file_edit"]
timestamp: 2026-10-01T18:10:17.765139+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

A patch removed conditional environment variable configuration from cli.py. The deleted code set IMGTAGPLUS_FFSA and IMGTAGPLUS_SANDBOX_DIR based on the ffsa and sandbox_dir function parameters before launching the server subprocess. This simplifies the process environment setup by always passing only PYTHONPATH.

## Facts
- Removed lines setting env["IMGTAGPLUS_FFSA"] = "1" when ffsa is truthy
- Removed lines setting env["IMGTAGPLUS_SANDBOX_DIR"] = str(sandbox_dir) when sandbox_dir is truthy
- Patch applied successfully; lint status ok
- Modified file: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py around line 80

## Concepts
- environment variables
- subprocess
- CLI
- Python

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
