---
type: CommandRun
title: Grep hermes-gateway logs for API server activity
description: terminal command inspected gateway.log and journalctl for api_server, /v1 endpoints, errors, and runs
resource: agentmemory://observation/obs_mxyjvdho_50c97b2d104d
tags: ["API server", "hermes-gateway logs", "network exposure security warning", "API key rejection", "unsandboxed terminal backend", "commandrun"]
timestamp: 2026-12-22T10:17:33.708122+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to search hermes-gateway logs for API server events and /v1 endpoint traffic. The output shows the API server cycling connect/disconnect states on port 8642, emitting a prominent security warning about binding to 0.0.0.0 with an unsandboxed local backend, and rejecting invalid API key attempts from internal IPs 10.1.2.7 and 10.1.2.1 targeting /v1/capabilities. Inbound messages from user h:94f9c4e760 were also observed across several chats. This matters because it exposes a network-accessible, unsandboxed agent endpoint and repeated unauthorized access attempts.

## Facts
- Command ran: grep -iE "api_server|/v1/runs|POST /v1" on /home/davec/.hermes/logs/gateway.log plus journalctl --user -u hermes-gateway --since "15 min ago"
- API server repeatedly connected/disconnected on 2026-12-22 around 03:43, listening on http://127.0.0.1:8642 then http://0.0.0.0:8642 with model hermes-agent
- Security warning emitted: API server network-accessible on 0.0.0.0 while terminal backend is 'local' (unsandboxed); agent work runs as host user with full terminal/file access
- Two invalid API key rejections logged: remote 10.1.2.7 GET /v1/capabilities curl/8.7.1 and remote 10.1.2.1 GET /v1/capabilities curl/8.14.1
- Inbound API server messages recorded for user h:94f9c4e760 across multiple chats
- Command completed successfully with status ok, duration 1660 ms

## Concepts
- API server
- hermes-gateway logs
- network exposure security warning
- API key rejection
- unsandboxed terminal backend

## Files
- `/home/davec/.hermes/logs/gateway.log`

_Importance: 5 · Confidence: 1_
