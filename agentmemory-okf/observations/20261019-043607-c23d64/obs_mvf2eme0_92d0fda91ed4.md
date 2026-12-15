---
type: Search
title: Grep for command dispatch and quick command logic
description: Investigating command execution flow in tui_gateway
resource: agentmemory://observation/obs_mvf2eme0_92d0fda91ed4
tags: ["command dispatch pattern", "subprocesses", "command dispatching stages", "TUI gateway", "search"]
timestamp: 2026-10-19T09:41:36.597657+00:00
source: agentmemory
session_id: 20261019_043607_c23d64
importance: 5
confidence: 1
---
# Summary

The user searched for implementation details of command dispatching and quick commands within the TUI gateway. The results reveal a tiered dispatch system where '_dispatch_quick' is the first stage and uses subprocess.run for execution.

## Facts
- The file ~/.hermes/hermes-agent/tui_gateway/methods_tools.py contains logic for 'command.dispatch'.
- Line 574 defines '_dispatch_quick(rid, params, session, name, arg)'.
- Line 1104 shows a hierarchy of dispatch stages: (_dispatch_quick, _dispatch_plugin, _dispatch_bundle, _dispatch_skill, _SLASH_BUILTINS.get(name)).
- Line 581 uses subprocess.run to execute commands fetched from 'qc' (quick commands).
- Error code 4018 is used to redirect skill commands to command.dispatch.

## Concepts
- command dispatch pattern
- subprocesses
- command dispatching stages
- TUI gateway

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
