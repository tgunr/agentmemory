---
type: Search
title: Found ffsa/sandbox references across three test files
description: Searched content in /Users/davec/Desktop/DXF/imgtagplus-fork/tests for pattern ffsa|sandbox|FFSA
resource: agentmemory://observation/obs_muptz9wj_496b1347bb78
tags: ["sandbox", "ffsa", "server config", "pytest", "monkeypatch", "search"]
timestamp: 2026-10-01T17:51:29.247910+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

A content search for ffsa/sandbox/FFSA patterns in the imgtagplus-fork tests directory returned matches in three test files covering CLI server configuration, directory browsing sandbox enforcement, and tagging path validation. The results confirm ffsa is used as a boolean config flag and sandbox_dir/sandbox_root define the allowed filesystem boundary.

## Facts
- test_cli.py contains ffsa and sandbox_dir in state file writes, server daemon start calls, config load/save assertions, and restart daemon tests
- test_server_browse.py sets FFSA_ENABLED and SANDBOX_ROOT via monkeypatch, tests path outside sandbox rejection and sandbox directory listing
- test_server_tagging.py sets FFSA_ENABLED and SANDBOX_ROOT via monkeypatch, tests input/output directory rejection outside sandbox
- Total search count was 40 matches across the tests directory

## Concepts
- sandbox
- ffsa
- server config
- pytest
- monkeypatch

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_cli.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 5 · Confidence: 1_
