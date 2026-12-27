---
type: Search
title: Branch session handling in Hermes agent source
description: grep results from hermes_state_sessions.py and cli_session_mixin.py
resource: agentmemory://observation/obs_munxe5n7_41a90dbf5128
tags: ["branch sessions", "_branched_from marker", "git_branch", "session forking and inheritance", "/branch command", "search"]
timestamp: 2026-09-30T09:51:30.064869+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

Searched Hermes agent source for branch session logic. Found that _branched_from is a model_config marker written by /branch at session creation to distinguish branch/reset sessions from sub-agent runs, while git_branch and git_repo_root are tracked SQL columns updated during session operations. Issue #20856 relates to tui_shutdown potentially overwriting the branched marker.

## Facts
- hermes_state_sessions.py line 32: workspace grouping key docstring notes branch is excluded
- hermes_state_sessions.py line 114: _branched_from marker in model_config written by /branch at session creation
- hermes_state_sessions.py line 117: legacy heuristic covers branch sessions where parent ended with 'branched'
- hermes_state_sessions.py line 256: checks markers _delegate_from and _branched_from
- hermes_state_sessions.py lines 538-550: git_branch and git_repo_root updated via SQL UPDATE
- cli_session_mixin.py line 768: references /branch command with prefill=False for programmatic callers
- cli_session_mixin.py lines 808, 847: /branch hook invalidates per-turn document caches when rewound=True
- issue #20856 referenced regarding tui_shutdown overwriting 'branched' marker

## Concepts
- branch sessions
- _branched_from marker
- git_branch
- session forking and inheritance
- /branch command

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_sessions.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_session_mixin.py`

_Importance: 5 · Confidence: 1_
