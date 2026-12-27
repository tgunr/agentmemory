---
type: Error
title: ImportError: _substitute_quick_command_args not found in tui_gateway.methods_tools
description: Diagnostic test of quick-command dispatch and argument substitution failed on import
resource: agentmemory://observation/obs_mto68n9e_304c23d8bf3d
tags: ["Python import error", "tui_gateway methods_tools", "quick command substitution", "split-module collision", "subprocess dispatch", "error"]
timestamp: 2026-09-05T09:19:27.165881+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

An agent tried to validate quick-command argument substitution and direct dispatch in the TUI gateway, but the import failed because the helper function does not exist in methods_tools.py. This blocks validation of the planned handler behavior and suggests the substitution logic is either named differently or implemented elsewhere.

## Facts
- ImportError: cannot import name '_substitute_quick_command_args' from 'tui_gateway.methods_tools' at /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Test attempted to import both _dispatch_quick and _substitute_quick_command_args from tui_gateway.methods_tools; only _dispatch_quick was expected to exist
- The test would have expanded "python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py \"$1\"" with arg "fix the login bug in redmine" and run it via subprocess with a 30s timeout
- Server reload is blocked by a split-module collision, so the test instead called _dispatch_quick directly using _load_cfg() plus subprocess
- Execution took 10.34 seconds and reused a remote kernel; no subprocess expansion or run was completed

## Concepts
- Python import error
- tui_gateway methods_tools
- quick command substitution
- split-module collision
- subprocess dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
