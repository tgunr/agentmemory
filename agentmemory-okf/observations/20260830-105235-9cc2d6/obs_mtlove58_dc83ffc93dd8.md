---
type: Error
title: Missing _hermes_home module blocks apply_test.py execution
description: Running /tmp/apply_test.py from the classify scripts directory fails with ModuleNotFoundError
resource: agentmemory://observation/obs_mtlove58_dc83ffc93dd8
tags: ["Python ModuleNotFoundError", "import resolution", "missing local module", "error"]
timestamp: 2026-09-03T15:37:43.001366+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

The test script failed at its first import because the _hermes_home module was not available to Python. This prevents the classification test from running and requires locating or installing the missing module before rerunning.

## Facts
- Command ran: cd ~/.hermes/skills/autonomous-ai-agents/classify/scripts; python3 /tmp/apply_test.py
- /tmp/apply_test.py line 3 contains: from _hermes_home import get_hermes_home
- Python raised ModuleNotFoundError: No module named '_hermes_home'
- The command still reported exit_code 0 despite the traceback

## Concepts
- Python ModuleNotFoundError
- import resolution
- missing local module

## Files
- `/tmp/apply_test.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts`

_Importance: 3 · Confidence: 1_
