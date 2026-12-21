---
type: file_edit
title: Add --port CLI argument to imgtagplus cli.py
description: imgtagplus/cli.py
resource: agentmemory://observation/obs_muoofdcv_dac61be649a8
tags: ["CLI argument parsing", "argparse", "environment variable configuration", "Web UI server port configuration", "file_edit"]
timestamp: 2026-09-30T22:28:16.348388+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

A --port CLI argument was added to imgtagplus/cli.py to allow specifying the Web UI port, with a fallback to DEFAULT_SERVER_PORT or the IMGTAGPLUS_PORT environment variable. The edit was applied via patch tool with successful lint validation.

## Facts
- Added --port argument (type=int, default=None) to argparse parser in cli.py
- Help text references DEFAULT_SERVER_PORT and env var IMGTAGPLUS_PORT
- Notes macOS AirPlay Receiver reserves port 5000
- Inserted after --restart-server, before --full-file-system-access (--ffsa)
- Patch applied successfully, lint status ok

## Concepts
- CLI argument parsing
- argparse
- environment variable configuration
- Web UI server port configuration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 5 · Confidence: 1_
