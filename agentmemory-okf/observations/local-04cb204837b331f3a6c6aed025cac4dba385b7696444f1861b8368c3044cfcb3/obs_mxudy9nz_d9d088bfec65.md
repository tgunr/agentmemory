---
type: CommandRun
title: Smoke tests pass; plist config validation fails on malformed XML
description: Combined run in t_910c8483 workspace
resource: agentmemory://observation/obs_mxudy9nz_d9d088bfec65
tags: ["plist validation", "XML parse error", "smoke test", "commandrun"]
timestamp: 2026-12-19T12:20:46.319968+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 6
confidence: 1
---
# Summary

The smoke test suite completed successfully with all 37 checks passing, including live requests against the mock Hermes endpoint. The subsequent config validation script failed because the plist file it parses contains a mismatched XML tag around line 99, column 25, indicating malformed configuration XML that must be corrected.

## Facts
- Smoke test: 37 checks passed, 0 failed against mock Hermes endpoint at http://127.0.0.1:8643
- validate-config.py failed at line 25 (plistlib.load) with ExpatError: mismatched tag at line 99, column 25
- Workspace path: /home/davec/.hermes/kanban/workspaces/t_910c8483
- Validator script: tools/validate-config.py

## Concepts
- plist validation
- XML parse error
- smoke test

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/validate-config.py`

_Importance: 6 · Confidence: 1_
