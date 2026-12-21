---
type: FileRead
title: PopClip → Hermes integration contract read
description: Read INTEGRATION.md from workspace t_1d79f8ff
resource: agentmemory://observation/obs_mxubu2vv_2c7f681b3c32
tags: ["API integration contract", "PopClip JavaScript action", "Hermes API server", "bearer token authentication", "fire-and-forget vs synchronous actions", "fileread"]
timestamp: 2026-12-19T11:21:31.675960+00:00
source: agentmemory
session_id: local-00ccf84c335c67ad55ce1895147573a4337d30fde9ac02ae31bcf2d13509d643
importance: 7
confidence: 1
---
# Summary

Read the PopClip → Hermes integration contract (INTEGRATION.md). The document defines architectural decisions for implementing PopClip actions that send text to Hermes via its OpenAI-compatible API server. It specifies transport (PopClip JS action with axios), endpoints (/v1/runs for send, /v1/chat/completions for ask), auth (bearer API_SERVER_KEY), conversation tracking, and notes the API server is not yet enabled on the host machine (pve.local), requiring a deployment step.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_1d79f8ff/popclip-hermes/INTEGRATION.md
- Document status: contract only, no extension code included
- Owner task: t_1d79f8ff, parent task t_025d5325
- Transport: PopClip JavaScript action using axios over XMLHttpRequest (not shell script or URL action)
- Ingest endpoint: Hermes API server at gateway/platforms/api_server.py, OpenAI-compatible HTTP surface
- Default action: send — POST {base}/v1/runs returning 202 (fire-and-forget)
- Secondary action: ask — POST {base}/v1/chat/completions (synchronous)
- Auth: Authorization: Bearer API_SERVER_KEY, compared timing-safely, 401 on mismatch
- Conversation id: X-Hermes-Session-Key header or session_id in body, both configurable
- Selection source: popclip.input.text → pasteboard.text fallback → error
- API server default bind: 127.0.0.1:8642, not currently enabled on pve.local
- Per-profile routing via http://host:port/p/{profile}/v1/... when gateway.multiplex_profiles is on
- hermes:// scheme registered by Hermes Desktop only, not a chat-ingest channel today

## Concepts
- API integration contract
- PopClip JavaScript action
- Hermes API server
- bearer token authentication
- fire-and-forget vs synchronous actions

## Files
- `/home/davec/.hermes/kanban/workspaces/t_1d79f8ff/popclip-hermes/INTEGRATION.md`

_Importance: 7 · Confidence: 1_
