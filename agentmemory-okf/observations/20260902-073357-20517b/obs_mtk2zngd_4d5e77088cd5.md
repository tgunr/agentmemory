---
type: Search
title: SSH environment handling in terminal_tool.py
description: Searched terminal_tool.py for SSH-related patterns
resource: agentmemory://observation/obs_mtk2zngd_4d5e77088cd5
tags: ["SSH backend environment handling", "SSHEnvironment isolation", "terminal_tool environment routing", "search"]
timestamp: 2026-09-02T12:37:23.961914+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 1
---
# Summary

Searched terminal_tool.py for SSH-related code and found extensive SSH environment integration including imports, cwd defaults, session isolation logic for remote hosts, and backend routing. The tool correctly scopes SSH environments per-session to prevent cross-host command execution.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/tools/terminal_tool.py
- Pattern matched: ssh|SSHBackend|ssh_backend|remote
- Total matches: 218 (output truncated)
- Imports SSHEnvironment from tools.environments.ssh at line 1124
- SSH backend cwd defaults to "~" at line 1802-1803
- Session key isolation prevents SSHEnvironment reuse across remote hosts (lines 1493-1498)
- Backend-specific env filtering treats ssh as non-container at lines 1654, 1675
- Herfmes CLI config _is_ssh_remote_tilde_cwd referenced at line 1814

## Concepts
- SSH backend environment handling
- SSHEnvironment isolation
- terminal_tool environment routing

## Files
- `/Users/davec/.hermes/hermes-agent/tools/terminal_tool.py`

_Importance: 5 · Confidence: 1_
