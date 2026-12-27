---
type: Search
title: Found ffsa and sandbox references in test files
description: Searched content in /Users/davec/Desktop/DXF/imgtagplus-fork/tests for pattern sandbox|ffsa|FFSA
resource: agentmemory://observation/obs_mupthjcf_d7e8b9a31c9a
tags: ["ffsa flag", "sandbox security", "CLI configuration", "path traversal protection", "search"]
timestamp: 2026-10-01T17:37:41.675749+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

A content search across the test directory found 40 matches spanning three test files. The results reveal that ffsa is a boolean flag controlling sandbox mode, exposed via CLI flags and the IMGTAGPLUS_FFSA environment variable, while sandbox_dir configures an allowed root directory. Server tests enforce path confinement, rejecting tagging and browse operations outside the sandbox with access denied errors.

## Facts
- test_cli.py references ffsa flag in start_server_daemon, _save_server_config, _load_server_config, and IMGTAGPLUS_FFSA env var set to "1" when ffsa=True
- test_server_tagging.py tests FFSA_ENABLED, SANDBOX_ROOT, sandbox_root directory creation, and "Access denied: path outside sandbox" responses
- test_server_browse.py tests browse directory rejection for paths outside sandbox with "Access denied: Path is outside the sandbox" detail
- Tests use tmp_path for sandbox roots and monkeypatch server.FFSA_ENABLED and server.SANDBOX_ROOT
- CLI config persists state with keys "ffsa" (boolean) and "sandbox_dir" (nullable path)

## Concepts
- ffsa flag
- sandbox security
- CLI configuration
- path traversal protection

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_cli.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_browse.py`

_Importance: 5 · Confidence: 1_
