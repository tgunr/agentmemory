---
type: FileRead
title: Hermes gateway state read
description: Gateway process is running; email connected, Telegram and BlueBubbles disconnected.
resource: agentmemory://observation/obs_mtd48ggb_00b97ee328d3
tags: ["Hermes gateway", "gateway state file", "platform connectivity", "BlueBubbles", "external supervisor", "Telegram", "email integration", "fileread"]
timestamp: 2026-08-28T15:37:51.176864+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

The file reports the Hermes gateway running under an external supervisor with no restart requested and zero active agents. Email is connected, while Telegram and BlueBubbles are disconnected; BlueBubbles is flagged for attention with an active retry start time. This state can be used to diagnose platform connectivity and process health.

## Facts
- Read /Users/davec/.hermes/gateway_state.json, size 1076 bytes, total_lines 0, not truncated and not binary.
- Hermes gateway PID is 55516 with gateway_state running, exit_reason null, restart_requested false, and active_agents 0.
- Gateway argv includes /Users/davec/.hermes/hermes-agent/hermes_cli/main.py gateway run --replace --external-supervisor, with start_time 178793093621.
- Telegram is disconnected with no error code or message and updated_at 2026-08-17T14:49:16.454665+00:00.
- Email is connected with writer_pid 55516, writer_start_time 178793093621, and updated_at 2026-08-28T15:29:05.104543+00:00.
- BlueBubbles is disconnected, needs_attention true, with no error code or message, retrying_since 2026-08-27T11:02:28.471518+00:00, writer_pid 7814, and writer_start_time 178783841711.
- Overall updated_at is 2026-08-28T15:29:05.123060+00:00; code_version is 0.20.6 and code_sha is 73bd9b74d5177e0bb6e7ba4cb3c582b1eeed1658; session_store status is ok.

## Concepts
- Hermes gateway
- gateway state file
- platform connectivity
- BlueBubbles
- external supervisor
- Telegram
- email integration

## Files
- `/Users/davec/.hermes/gateway_state.json`

_Importance: 3 · Confidence: 1_
