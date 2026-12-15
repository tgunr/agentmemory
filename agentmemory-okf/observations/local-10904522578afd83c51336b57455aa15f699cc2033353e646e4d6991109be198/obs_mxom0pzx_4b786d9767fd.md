---
type: discovery
title: Investigate agent working directory resolution
description: Analyzing runtime_cwd.py and system logs
resource: agentmemory://observation/obs_mxom0pzx_4b786d9767fd
tags: ["working directory resolution", "ContextVar", "session scoping", "runtime environment", "terminal_env", "discovery"]
timestamp: 2026-12-15T11:20:00.669791+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 6
confidence: 1
---
# Summary

The agent performed a deep dive into how the working directory is managed within the Hermes runtime. It examined the implementation of `runtime_cwd.py` to understand the relationship between `TERMINAL_CWD`, session-scoped CWDs, and the package root, while also searching logs for specific error patterns and timestamps.

## Facts
- The function `resolve_agent_cwd` is the single source of truth for the agent working directory.
- `TERMINAL_CWD` is the runtime carrier for the configured working directory, bridged during gateway/cron startup.
- Multi-session gateways can pin a logical cwd via `_SESSION_CWD` using `ContextVar`.
- `scope_terminal_cwd` attempts to use `terminal_backends.terminal_scope.terminal_env` before falling back to `os.environ`.
- The `_PACKAGE_ROOT` is defined using `project_root_str()` from `hermes_cli._startup_fast`.

## Concepts
- working directory resolution
- ContextVar
- session scoping
- runtime environment
- terminal_env

## Files
- `~/.hermes/hermes-agent/agent/runtime_cwd.py`
- `~/.hermes/logs/agent.log`
- `~/.hermes/logs/errors.log`

_Importance: 6 · Confidence: 1_
