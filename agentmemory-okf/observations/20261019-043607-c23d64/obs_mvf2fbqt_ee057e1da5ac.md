---
type: CommandRun
title: Search for quick_command and timeout implementations
description: Investigating execution patterns in gateway and CLI
resource: agentmemory://observation/obs_mvf2fbqt_ee057e1da5ac
tags: ["quick_commands", "subprocess timeout", "asyncio.wait_for", "agent lifecycle management", "commandrun"]
timestamp: 2026-10-19T09:42:09.457164+00:00
source: agentmemory
session_id: 20261019_043607_c23d64
importance: 5
confidence: 1
---
# Summary

The user performed a grep search across the gateway and CLI components to locate how quick commands and timeouts are handled. This reveals the specific methods and timeout constants used for command execution and agent lifecycle management.

## Facts
- run_inbound.py implements `_hm_run_exec_quick_command` which uses `asyncio.wait_for` with a 30s timeout.
- run_inbound.py uses `HERMES_AGENT_TIMEOUT` (default 1800s) to manage stale agent states.
- cli.py implements `_run_quick_command` using `subprocess.run` with a 30s timeout.
- cli.py supports a `TERMINAL_TIMEOUT` environment variable (default 60s).
- Quick commands are retrieved from a `quick_commands` mapping in the configuration.

## Concepts
- quick_commands
- subprocess timeout
- asyncio.wait_for
- agent lifecycle management

## Files
- `~/.hermes/hermes-agent/gateway/run_inbound.py`
- `~/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
