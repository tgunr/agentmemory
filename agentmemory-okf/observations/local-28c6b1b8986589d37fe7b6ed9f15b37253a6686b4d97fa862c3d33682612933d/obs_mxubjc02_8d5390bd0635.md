---
type: CommandRun
title: Inspected Hermes gateway API server endpoints and session message routes
description: Ran grep and sed on gateway/platforms/api_server.py to map API capability and session message endpoints.
resource: agentmemory://observation/obs_mxubjc02_8d5390bd0635
tags: ["Hermes Agent API server", "REST endpoint routing", "session messages API", "capability advertisement", "approval event choices", "commandrun"]
timestamp: 2026-12-19T11:13:10.274416+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

The agent inspected the Hermes gateway API server to understand how session message retrieval and capability advertisement are implemented. The output confirms REST routes for session messages and a broad capability table useful for integration or debugging.

## Facts
- Command searched api_server.py for message-related lines and printed lines 55-110.
- Routing entries found at lines 1533-1534: GET /api/sessions/{session_id}/messages mapped to _handle_session_messages and GET /api/sessions/{session_id}/messages/{message_id} mapped to _handle_session_message.
- Capability endpoint table includes health, models, chat completions, responses, runs and run events/approval/steer/stop/resolve-unknown, skills, toolsets, session create/update/delete/fork/chat/chat-stream/model-lock, and session_messages.
- The same file defines session_continuity_header as X-Hermes-Session-Id and session_key_header as X-Hermes-Session-Key.
- Approval event helper logic returns choices once/deny when smart denied or session not allowed; otherwise includes session and always when permitted.

## Concepts
- Hermes Agent API server
- REST endpoint routing
- session messages API
- capability advertisement
- approval event choices

## Files
- `~/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 4 · Confidence: 1_
