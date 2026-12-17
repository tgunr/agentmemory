---
type: file_edit
title: Refactor kilo_usage.py constants
description: Replacing BTT MCP configuration with local status file path
resource: agentmemory://observation/obs_mtlrnuqq_346df7676847
tags: ["constant refactoring", "file path management", "Python os.path", "file_edit"]
timestamp: 2026-09-03T16:55:50.108864+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

The script was updated to transition from using BTT MCP variables to a local status file. This change modifies how usage status is stored or communicated within the Hermes environment.

## Facts
- Removed BTT_MCP_URL and BTT_VAR_NAME constants
- Added STATUS_FILE constant pointing to ~/.hermes/scripts/kilo_usage_status.txt
- Retained KILO_TRPC_BASE constant

## Concepts
- constant refactoring
- file path management
- Python os.path

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 5 · Confidence: 1_
