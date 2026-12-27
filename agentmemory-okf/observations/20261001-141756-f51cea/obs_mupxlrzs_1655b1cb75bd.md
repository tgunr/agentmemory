---
type: Error
title: Git commit blocked by Tirith security scan
description: Nested executable body could not be resolved in multi-line commit command
resource: agentmemory://observation/obs_mupxlrzs_1655b1cb75bd
tags: ["git commit", "security scan block", "Tirith", "error"]
timestamp: 2026-10-01T19:32:57.974072+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 4
confidence: 1
---
# Summary

The git commit with a multi-line -m message was blocked by Tirith's security scanner, which could not resolve the nested executable body in the command. The commit intended to record vector rasterization feature changes across converter.py, scanner.py, app.py, tests, and dependency files. No commit was made.

## Facts
- Command: git commit -m "feat(vector): tag SVG/DXF drawings via on-the-fly rasterization..." with multi-line message
- Exit code: -1 (blocked)
- Block reason: Tirith security scan flagged nested executable body could not be resolved
- Security scan also noted single-query mode has no user present to approve

## Concepts
- git commit
- security scan block
- Tirith

## Files
- `imgtagplus/converter.py`
- `imgtagplus/scanner.py`
- `imgtagplus/app.py`
- `pyproject.toml`
- `requirements-full.txt`

_Importance: 4 · Confidence: 1_
