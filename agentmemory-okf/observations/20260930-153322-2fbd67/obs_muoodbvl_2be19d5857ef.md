---
type: file_edit
title: Add _get_server_port helper to cli.py
description: Implementation of environment-based port resolution
resource: agentmemory://observation/obs_muoodbvl_2be19d5857ef
tags: ["environment variables", "port resolution", "error handling", "file_edit"]
timestamp: 2026-09-30T22:26:41.118219+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 4
confidence: 1
---
# Summary

A new helper function _get_server_port was added to cli.py to allow configuration of the server port via environment variables. This provides more flexibility for the CLI when running the Web UI.

## Facts
- Added _get_server_port function to handle Web UI port resolution.
- Uses IMGTAGPLUS_PORT environment variable if available.
- Defaults to port 5000 if the environment variable is missing or invalid.

## Concepts
- environment variables
- port resolution
- error handling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
