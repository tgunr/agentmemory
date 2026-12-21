---
type: FileRead
title: Read tui_gateway/server.py lines 620-664
description: post_tool_call hook output for read_file on server.py
resource: agentmemory://observation/obs_mxuy6ckw_5fb7e9f2abb8
tags: ["JSON-RPC transport broadcasting", "Approval consent prompts", "Session reconnect snapshots", "TUI gateway server", "fileread"]
timestamp: 2026-12-19T21:46:55.664488+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

Read a section of the Hermes TUI gateway server source showing three internal functions: global event broadcasting to live transports, approval request payload construction with redaction, and open request tracking for session reconnection. This reveals how the server fans out session-less events, builds consent prompts for client approval, and mirrors pending requests under turn isolation so detached clients can resume them.

## Facts
- File path: /home/davec/.hermes/hermes-agent/tui_gateway/server.py
- Read lines 620-664 of 1993 total lines; output truncated, hint suggests offset=665 to continue
- _broadcast_global_event fans session-less global events to connected transports, falls back to stdio JSON-RPC channel when no targets exist
- _approval_request_payload builds client-safe approval payload with choices (once/session/always/deny) and redacts command, description, path, host, label, risk via gateway.run._redact_approval_command
- _open_requests tracks server-to-client requests awaiting renderer response for reconnect snapshots (session.resume, session.activate, session.events.since)
- Tool call succeeded with no error; duration 58ms

## Concepts
- JSON-RPC transport broadcasting
- Approval consent prompts
- Session reconnect snapshots
- TUI gateway server

## Files
- `/home/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
