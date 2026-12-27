---
type: CommandRun
title: Diagnostic script failed importing _hermes_home
description: Created and ran /tmp/apply_test.py to inspect Hermes optimize route metadata.
resource: agentmemory://observation/obs_mtlov4vp_a66eaa6617b7
tags: ["Python import error", "ModuleNotFoundError", "import path resolution", "Hermes optimization metadata", "terminal diagnostic script", "commandrun"]
timestamp: 2026-09-03T15:37:30.994840+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

A terminal diagnostic script was generated to inspect Hermes optimization route metadata, but it failed before reading the state file because _hermes_home was not importable. This indicates an import-path or environment issue in the classify skill helper setup.

## Facts
- Command ran with cwd /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts.
- Created /tmp/apply_test.py with a heredoc; it imports get_hermes_home from _hermes_home and reads ~/.hermes/.optimize_last.json.
- Script was intended to print route provider/model and the first 80 characters of prompt.
- Execution stopped at import with ModuleNotFoundError: No module named '_hermes_home'; reported exit_code was 0.

## Concepts
- Python import error
- ModuleNotFoundError
- import path resolution
- Hermes optimization metadata
- terminal diagnostic script

## Files
- `/tmp/apply_test.py`

_Importance: 4 · Confidence: 1_
