---
type: CommandRun
title: Inspected _handle_restart_command in slash_commands.py
description: grep and sed on /home/davec/.hermes/hermes-agent/gateway/slash_commands.py
resource: agentmemory://observation/obs_mxyfa7mv_6d24c7c16a47
tags: ["slash command handling", "graceful shutdown", "idempotency check", "PTB get_updates", "commandrun"]
timestamp: 2026-12-22T08:09:07.879292+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal grep/sed command inspected slash_commands.py and surfaced the _handle_restart_command implementation starting at line 679. The method implements /restart handling with an idempotency guard that prevents restart loops when PTB's graceful-shutdown get_updates ACK fails and redelivers the same restart event to a fresh gateway instance.

## Facts
- Line 679 defines async def _handle_restart_command(self, event: MessageEvent) -> str | EphemeralReply | None
- Method handles /restart command by draining active work then restarting the gateway
- Uses _is_stale_restart_redelivery(idempotency check) to ignore redelivered /restart from PTB graceful-shutdown get_updates ACK failures
- Imports _hermes_home from gateway.run inside the method body
- Logs ignored redelivered restart events with platform and update_id

## Concepts
- slash command handling
- graceful shutdown
- idempotency check
- PTB get_updates

## Files
- `/home/davec/.hermes/hermes-agent/gateway/slash_commands.py`

_Importance: 5 · Confidence: 1_
