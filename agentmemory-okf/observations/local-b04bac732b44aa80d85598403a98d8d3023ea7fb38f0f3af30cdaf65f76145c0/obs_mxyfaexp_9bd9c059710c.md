---
type: CommandRun
title: Discovered pause_gateway_for_update gateway control implementation
description: Terminal command inspected control_socket.py and CLI call sites for pause-for-update logic
resource: agentmemory://observation/obs_mxyfaexp_9bd9c059710c
tags: ["gateway control socket", "pause-for-update", "socket migration #92091", "IPC pipe query", "commandrun"]
timestamp: 2026-12-22T08:09:17.341505+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the gateway control socket code and its CLI consumers, revealing pause_gateway_for_update as the socket-based replacement for legacy signal/tree-kill pause paths. The function asks the serving gateway to pause for an update through an IPC control command, returning a structured ACK or None. Several CLI modules already import and invoke it, indicating active adoption during the ongoing socket migration (#92091).

## Facts
- pause_gateway_for_update is defined in /home/davec/.hermes/hermes-agent/gateway/control_socket.py around lines 640-690
- It sends a "pause-for-update" command via query_gateway_control and returns an ACK dict with keys: pausing, already_stopping, pid, drain_timeout, force, waiting_on, or None when no gateway answers
- Default behavior is graceful restart when idle; force=true stops live work immediately; gateways predating the verb answer without "force": true
- This is Step 2 of the socket migration tracked in issue #92091
- Cancel support exists via cancel_gateway_update_pause sending "cancel-update-pause"
- Call sites include cli_snapshot.py (lines 65, 87), data_cleanup_holders.py (lines 48, 60), and update_cmd_posix_pause.py (lines 456, 460)

## Concepts
- gateway control socket
- pause-for-update
- socket migration #92091
- IPC pipe query

## Files
- `/home/davec/.hermes/hermes-agent/gateway/control_socket.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/cli_snapshot.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/data_cleanup_holders.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/update_cmd_posix_pause.py`

_Importance: 5 · Confidence: 1_
