---
type: file_edit
title: Add compression context_length default in config_defaults.py
description: Diff of hermes_cli/config_defaults.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mvwp1jab_f389871c5b57
tags: ["config defaults", "auxiliary compression model settings", "context_length summariser window", "hermes config set validation", "agent_init config reading", "no_progress_timeout", "file_edit"]
timestamp: 2026-10-31T17:47:22.206519+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 6
confidence: 1
---
# Summary

Inspected the working-tree diff for hermes_cli/config_defaults.py, which registers a new auxiliary.compression.context_length default of None alongside the existing 120s timeout and no_progress_timeout setting. Registration is required because agent_init reads this key as the summariser's context window when the endpoint cannot report one, and unregistered keys trigger a warning from `hermes config set`. This is a small but consequential config-schema change for compression behavior.

## Facts
- Changed `"compression": _aux(120, no_progress_timeout=None)` to `_aux(120, no_progress_timeout=None, context_length=None)` in DEFAULT_CONFIG
- context_length is only read for compression: agent_init reads auxiliary.compression.context_length as the summariser's window when the endpoint cannot report it
- Declared in defaults so the key is recognized; an unregistered reader makes `hermes config set` warn "Hermes may not read it"
- Preceding comment explains no_progress_timeout = seconds a streamed call goes without a substantive chunk before failing fast into retry/fallback; None = built-in 60s default; independent of "timeout" overall request budget; see issue #108104
- Neighboring keys in _aux group: skills_hub (30), approval (30, classifier — fast/cheap model recommended)
- git diff exit code 0; hunk at line ~749; blob index 6a8f238d04..dcdebfc216

## Concepts
- config defaults
- auxiliary compression model settings
- context_length summariser window
- hermes config set validation
- agent_init config reading
- no_progress_timeout

## Files
- `~/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 6 · Confidence: 1_
