---
type: CommandRun
title: Ruff check failed due to long line in server.py
description: Post-tool lint command in the imgtagplus repository
resource: agentmemory://observation/obs_muokuo53_dcb0baa4a6f2
tags: ["Ruff", "lint", "E501 line length", "Python", "imgtagplus", "commandrun"]
timestamp: 2026-09-30T20:48:11.696238+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 3
confidence: 1
---
# Summary

A Ruff lint check was run across three imgtagplus Python files. It failed on a single overly long line in imgtagplus/server.py, so the check did not pass.

## Facts
- Ran /tmp/imgtagplus-venv/bin/python -m ruff check on imgtagplus/server.py, tests/test_server_origin.py, and imgtagplus/cli.py from /Users/davec/Desktop/DXF/imgtagplus.
- Ruff reported one E501 error: line too long (128 > 120) at imgtagplus/server.py:368:121.
- The long line is a log dictionary passed to _enqueue_latest containing a WARNING message about a stop signal and the job stopping after the current image.
- The command exited with code 1 and did not print RUFF-OK.

## Concepts
- Ruff
- lint
- E501 line length
- Python
- imgtagplus

## Files
- `imgtagplus/server.py`
- `tests/test_server_origin.py`
- `imgtagplus/cli.py`

_Importance: 3 · Confidence: 1_
