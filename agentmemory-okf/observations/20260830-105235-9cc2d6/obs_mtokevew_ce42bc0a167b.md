---
type: Search
title: gateway/run.py subprocess execution patterns discovered
description: grep for quick_commands/exec_cmd/subprocess/shell in ~/.hermes/hermes-agent/gateway/run.py
resource: agentmemory://observation/obs_mtokevew_ce42bc0a167b
tags: ["asyncio.create_subprocess_exec", "subprocess execution", "environment isolation", "persistent shell", "search"]
timestamp: 2026-09-05T15:56:12.278262+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A grep search of ~/.hermes/hermes-agent/gateway/run.py revealed that command execution uses asyncio.create_subprocess_exec at line 2445 with piped stdout/stderr. The file configures a persistent_shell via the TERMINAL_PERSISTENT_SHELL environment variable and includes security comments about preventing subprocesses from inheriting cross-profile secrets. Performance notes indicate ps aux was replaced with /proc scanning to avoid ~3s blocking.

## Facts
- Line 2445: proc = await asyncio.create_subprocess_exec( is the subprocess execution entry point
- Line 2448: stdout/stderr set to asyncio.subprocess.PIPE
- Line 1848: "persistent_shell": "TERMINAL_PERSISTENT_SHELL" env var mapping
- Line 1656: comment notes subprocesses must never inherit cross-profile secrets via os.environ
- Line 1858: SSH cwd is interpreted by remote shell; keep "~"
- Line 4904: ps aux avoided because it once blocked ~3s; uses /proc snapshot instead
- No quick_commands or exec_cmd matches found in the file

## Concepts
- asyncio.create_subprocess_exec
- subprocess execution
- environment isolation
- persistent shell

## Files
- `~/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
