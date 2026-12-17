---
type: CommandRun
title: Locate lifecycle guard and terminal tools
description: Searching for specific Python files in the hermes-agent directory
resource: agentmemory://observation/obs_mx8z9icw_c2c9184e6fca
tags: ["file discovery", "terminal tools", "worktrees", "lifecycle guard", "commandrun"]
timestamp: 2026-12-04T12:46:26.864881+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 3
confidence: 1
---
# Summary

The user executed a find command to locate the lifecycle guard and terminal-related tools within the hermes-agent directory. This helps map the project structure and identify relevant tool implementations and their corresponding tests.

## Facts
- Found lifecycle_guard.py in main repo and a worktree: foil-mailman
- Found multiple terminal tool implementations in tools/ and tests/
- Terminal tools include read_terminal_tool.py, terminal_tool.py, and close_terminal_tool.py

## Concepts
- file discovery
- terminal tools
- worktrees
- lifecycle guard

## Files
- `~/.hermes/hermes-agent/cron/lifecycle_guard.py`
- `~/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/cron/lifecycle_guard.py`
- `~/.hermes/hermes-agent/tools/terminal_tool.py`
- `~/.hermes/hermes-agent/tools/read_terminal_tool.py`
- `~/.hermes/hermes-agent/tools/close_terminal_tool.py`
- `~/.hermes/hermes-agent/tests/tools/test_terminal_tool.py`

_Importance: 3 · Confidence: 1_
