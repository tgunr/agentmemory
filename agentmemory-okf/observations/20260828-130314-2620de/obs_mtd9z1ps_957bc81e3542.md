---
type: discovery
title: Investigating agent CWD management and CD parsing
description: Searching codebase for working directory logic and command parsing
resource: agentmemory://observation/obs_mtd9z1ps_957bc81e3542
tags: ["working directory management", "machine-parseable markers", "CWD tracking", "stdout parsing", "discovery"]
timestamp: 2026-08-28T18:18:29.870386+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 6
confidence: 1
---
# Summary

The agent performed a grep-based investigation to understand how its current working directory (CWD) is tracked and how it detects directory changes (CD) via tool output. It identified that the agent relies on a specific machine-parseable marker (__HERMES_CWD_{session}__) in stdout to update its internal state.

## Facts
- mini_swe_runner.py manages self.cwd which is passed to tools.
- agent/subdirectory_hints.py uses self.working_dir for path relativity and ancestor checks.
- tui_gateway/host_supervisor.py sets self.cwd from a provided path or _repo_root().
- tools/environments/base.py specifically parses a "__HERMES_CWD_{session}__" marker from stdout to track directory changes.

## Concepts
- working directory management
- machine-parseable markers
- CWD tracking
- stdout parsing

## Files
- `mini_swe_runner.py`
- `agent/subdirectory_hints.py`
- `tui_gateway/host_supervisor.py`
- `tools/environments/base.py`

_Importance: 6 · Confidence: 1_
