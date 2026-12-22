---
type: CommandRun
title: Codebase search for shlex.quote and quick_commands in Hermes agent
description: execute_code ran grep searches across cli.py, gateway/run.py, and tui_gateway/*.py
resource: agentmemory://observation/obs_mu6wd6gc_ad914684faee
tags: ["shell command injection prevention", "shlex.quote", "quick_commands handler", "grep code search", "commandrun"]
timestamp: 2026-09-18T11:50:39.849331+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

An execute_code call ran three terminal grep commands inside the Hermes agent repository to locate shell quoting usage and quick command handling logic. It confirmed shlex.quote is used in tui_gateway/methods_complete.py for safe shell command construction, found quick_commands dispatch logic in cli.py with a documented precedence chain, and identified a shared substitute/quick pattern in a worktree copy of tui_gateway/methods_tools.py. This matters for understanding command injection safety and slash-command routing architecture.

## Facts
- shlex.quote found in tui_gateway/methods_complete.py:169 used to quote script and search_dir in f"sh -c {shlex.quote(script)} sh {shlex.quote(search_dir)}"
- quick_commands found in cli.py lines 3266-3274; slash input handler precedence documented as quick_commands -> plugins -> bundles -> skills -> prefix expansion
- File matching 'substitute.*quick|quick.*substitute' pattern: ./.kilo/worktrees/foil-mailman/tui_gateway/methods_tools.py
- Search executed in ~/.hermes/hermes-agent with remote, reused kernel (execution_count 6); duration 175.26s

## Concepts
- shell command injection prevention
- shlex.quote
- quick_commands handler
- grep code search

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_complete.py`
- `~/.hermes/hermes-agent/cli.py`
- `~/.hermes/hermes-agent/gateway/run.py`
- `./.kilo/worktrees/foil-mailman/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
