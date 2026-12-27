---
type: CommandRun
title: List gateway and tui_gateway test files
description: Ran ls on tests directory in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mufmuis1_bc1c9172b672
tags: ["test discovery", "Python test suite", "gateway tests", "commandrun"]
timestamp: 2026-09-24T14:34:08.394994+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 2
confidence: 1
---
# Summary

The agent ran a terminal command to enumerate test files in the hermes-agent repository, confirming the presence of tests/gateway/test_bang_shell.py and listing numerous tests under tests/tui_gateway/ plus top-level test directories. This was a routine file discovery operation with no modifications made.

## Facts
- Command executed in ~/.hermes/hermes-agent with exit code 0
- tests/gateway/test_bang_shell.py exists
- tests/tui_gateway/ contains test_attach_does_not_wait_for_agent.py, test_auto_continue.py, test_backend_dir_entries_preconfirmed.py, test_backend_heartbeat.py, test_billing_rpc.py, and others
- Top-level test directories include: acp_adapter, agent, ci, computer_use, conformance, cron, dashboard, docker, e2e, evals, fixtures, gateway, hermes_cli, hermes_platform, hermes_state, honcho_plugin, install, scripts, secret_sources, security, skills

## Concepts
- test discovery
- Python test suite
- gateway tests

## Files
- `tests/gateway/test_bang_shell.py`
- `tests/tui_gateway/`

_Importance: 2 · Confidence: 1_
