---
type: FileRead
title: Read PopClip to Hermes integration contract
description: First 120 lines of INTEGRATION.md in task workspace t_910c8483
resource: agentmemory://observation/obs_mxued3av_8e0e88ffeda4
tags: ["PopClip integration", "Hermes gateway API", "OpenAI-compatible API", "bearer authentication", "session routing", "fileread"]
timestamp: 2026-12-19T12:32:17.911508+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 7
confidence: 1
---
# Summary

The file establishes the implementation contract for integrating PopClip with Hermes through the Hermes gateway API server. It specifies transport, endpoints, authentication, conversation/session handling, selection fallback behavior, and deployment assumptions, while noting that the API server must be explicitly enabled.

## Facts
- Read /home/davec/.hermes/kanban/workspaces/t_910c8483/INTEGRATION.md using sed lines 1-120.
- Transport is a PopClip JavaScript action using bundled axios over PopClip XMLHttpRequest.
- Ingest endpoint is the Hermes API server (gateway/platforms/api_server.py) OpenAI-compatible HTTP surface.
- Default action is send via POST {base}/v1/runs, returning 202 immediately.
- Secondary action is ask via POST {base}/v1/chat/completions, with the reply shown in the PopClip bar or pasted.
- Authentication uses Authorization: Bearer API_SERVER_KEY.
- Conversation id uses X-Hermes-Session-Key header or session_id body; empty means a new conversation per invocation.
- Selection source is popclip.input.text, then pasteboard.text when empty and fallback is enabled, otherwise error.
- Deep links are not a chat-ingest channel; hermes:// exists and hermes://launch is supported.
- API server defaults to 127.0.0.1:8642 and is not currently enabled on this machine.
- Missing or incorrect bearer token returns 401 with a gateway_auth_error response.
- Per-profile routing uses /p/<profile>/v1/... and each profile requires its own API_SERVER_KEY.
- Only the first 120 lines were retrieved; the document continues beyond the shown excerpt.

## Concepts
- PopClip integration
- Hermes gateway API
- OpenAI-compatible API
- bearer authentication
- session routing

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/INTEGRATION.md`

_Importance: 7 · Confidence: 1_
