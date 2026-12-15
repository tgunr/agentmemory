---
type: discovery
title: Investigate session working directory management
description: Searching for usages of _SESSION_CWD and set_session_cwd
resource: agentmemory://observation/obs_mxnskspa_5dfd64a16939
tags: ["ContextVar", "session management", "current working directory", "logical cwd", "discovery"]
timestamp: 2026-12-14T21:35:48.814736+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The user performed a grep search to understand how the agent tracks and updates the current working directory (CWD) across different components. The results reveal a `ContextVar` based implementation used to maintain a logical CWD within the agent's runtime.

## Facts
- The agent uses a ContextVar named `HERMES_SESSION_CWD` stored in `_SESSION_CWD` to manage logical current working directories.
- `set_session_cwd` is used in `acp_adapter/server.py`, `tui_gateway/server.py`, and `gateway/session_context.py` to manage session state.
- The configuration variable `TERMINAL_CWD` exists in `/Users/davec/.hermes/.env`.

## Concepts
- ContextVar
- session management
- current working directory
- logical cwd

## Files
- `/Users/davec/.hermes/hermes-agent/agent/runtime_cwd.py`
- `/Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/agent/runtime_cwd.py`
- `/Users/davec/.hermes/.env`

_Importance: 5 · Confidence: 1_
