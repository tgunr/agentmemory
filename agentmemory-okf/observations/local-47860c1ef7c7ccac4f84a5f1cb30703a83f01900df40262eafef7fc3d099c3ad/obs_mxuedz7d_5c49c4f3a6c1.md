---
type: FileRead
title: Read INTEGRATION.md API documentation (lines 120-359)
description: Hermes PopClip API integration guide in kanban workspace
resource: agentmemory://observation/obs_mxuedz7d_5c49c4f3a6c1
tags: ["REST API", "idempotency key", "OpenAI-compatible chat completions", "PopClip integration", "SSE", "fileread"]
timestamp: 2026-12-19T12:32:59.257133+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 4
confidence: 1
---
# Summary

Read lines 120-359 of INTEGRATION.md, which documents the Hermes API integration for PopClip including synchronous chat completions, idempotency keys, session management, continuation endpoints, and the adapter envelope fallback. The read completed successfully with no errors.

## Facts
- Terminal command: sed -n '120,359p' INTEGRATION.md in /home/davec/.hermes/kanban/workspaces/t_910c8483
- Documentation covers §5.2 ask (synchronous POST /v1/chat/completions), §5.3 session continuation, §5.4 adapter envelope
- Idempotency-Key: 1-255 visible ASCII, 24h retention; identical retry returns 202 with Idempotency-Replayed: true; conflicting payload returns 409 idempotency_key_conflict
- PopClip feedback: popclip.showSuccess() on 202, §6 on failure
- Session owned by another surface is refused with 409 permission_denied; X-Hermes-Session-Key is the recommended way to keep sending into the same chat

## Concepts
- REST API
- idempotency key
- OpenAI-compatible chat completions
- PopClip integration
- SSE

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/INTEGRATION.md`

_Importance: 4 · Confidence: 1_
