---
type: CommandRun
title: Investigate session CWD and working directory tools
description: Querying state.db and searching codebase for directory manipulation capabilities
resource: agentmemory://observation/obs_mtd9xnur_94dd1540e6a1
tags: ["sqlite3 session management", "working directory manipulation", "cwd", "commandrun"]
timestamp: 2026-08-28T18:17:25.249100+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

The agent queried the SQLite state database to identify recent project directories and searched the hermes-agent source code for tools capable of changing the working directory. This was done to determine if the agent can programmatically navigate between project workspaces.

## Facts
- Recent sessions in state.db show active projects in /Volumes/projects/CarltonCrafted and /Volumes/projects/epoxy.
- Searched hermes-agent for methods to set or change the current working directory (cwd).
- Codebase contains many references to 'cwd' in state management, file operations, and CLI config, but no explicit 'set_cwd' tool was immediately identified in the grep results.

## Concepts
- sqlite3 session management
- working directory manipulation
- cwd

## Files
- `~/.hermes/profiles/cc/state.db`
- `~/.hermes/hermes-agent/tools/code_execution_tool.py`
- `~/.hermes/hermes-agent/hermes_state.py`
- `~/.hermes/hermes-agent/tools/file_operations.py`
- `~/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
