---
type: CommandRun
title: imgtagplus server start/stop fails with ModuleNotFoundError
description: uv run imgtagplus commands fail because module is not installed
resource: agentmemory://observation/obs_muvdatq8_e5a1181ebefb
tags: ["Python module not found", "uv run", "imgtagplus", "commandrun"]
timestamp: 2026-10-05T14:51:11.741620+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

The user tried to stop and restart the imgtagplus server on port 5002 using uv run, but both --stop-server and --start-server commands failed because the imgtagplus Python module was not found in the environment. Despite the ModuleNotFoundError output, the command returned exit code 0 and null error, which may mask the failure from automation.

## Facts
- Command attempted: IMGTAGPLUS_PORT=5002 IMGTAGPLUS_FFSA=1 uv run imgtagplus --stop-server
- Command attempted: IMGTAGPLUS_DEFAULT_DIR=/Users/davec/Desktop/DXF/Samples IMGTAGPLUS_PORT=5002 uv run imgtagplus --start-server --ffsa
- Both commands failed with ModuleNotFoundError: No module named 'imgtagplus'
- Exit code was 0 despite errors; error field was null
- Working directory: /Users/davec/Desktop/DXF/imgtagplus

## Concepts
- Python module not found
- uv run
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`

_Importance: 4 · Confidence: 1_
