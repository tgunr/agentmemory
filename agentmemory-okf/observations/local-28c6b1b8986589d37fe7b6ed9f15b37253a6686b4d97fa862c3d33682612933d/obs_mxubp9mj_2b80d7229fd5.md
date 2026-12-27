---
type: task
title: Completed PopClip→Hermes integration documentation
description: Kanban task t_1d79f8ff completed with INTEGRATION.md attached
resource: agentmemory://observation/obs_mxubp9mj_2b80d7229fd5
tags: ["PopClip integration", "Hermes API server", "fire-and-forget runs", "OpenAI-compatible chat completions", "session continuity", "deep links", "clipboard fallback", "local keychain", "task"]
timestamp: 2026-12-19T11:17:47.131649+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 7
confidence: 1
---
# Summary

Completed kanban task t_1d79f8ff by writing popclip-hermes/INTEGRATION.md, a 22,186-byte contract for PopClip to send requests to and ask questions of Hermes through the API server. The document defines endpoints, auth, session behavior, clipboard fallback, deep-link limitations, security, and deployment steps, while flagging that the API server is disabled locally and arbitrary deep-link chat text is not supported today.

## Facts
- Kanban task t_1d79f8ff was completed with run_id 162 and attachment id 82, INTEGRATION.md, size 22186 bytes.
- The integration uses the Hermes API server gateway by default at http://127.0.0.1:8642 and requires Authorization: Bearer API_SERVER_KEY; the secret PopClip option is stored in the local keychain.
- Default sending uses POST /v1/runs, which returns 202 and is fire-and-forget, with optional Idempotency-Key and X-Hermes-Session-Key; ask mode uses POST /v1/chat/completions synchronously.
- Conversation continuity uses the X-Hermes-Session-Key header or session_id in the body, where an empty value means a new conversation.
- The PopClip form is a JavaScript action with bundled axios, entitlements [network], and requirements [] so clipboard fallback can appear with no selection.
- hermes:// deep links are not a chat-ingest channel today: they register only known kinds and have no arbitrary composer prefill; hermes://launch is open-only, so arbitrary-text deep linking would need a product change.
- The API server is currently disabled on the host, so the deploy user must set API_SERVER_ENABLED and API_SERVER_KEY; this is documented as a deployment step rather than an assumption.
- No automated tests were run for this documentation task.

## Concepts
- PopClip integration
- Hermes API server
- fire-and-forget runs
- OpenAI-compatible chat completions
- session continuity
- deep links
- clipboard fallback
- local keychain
- deployment configuration

## Files
- `/home/davec/.hermes/kanban/workspaces/t_1d79f8ff/popclip-hermes/INTEGRATION.md`
- `/home/davec/.hermes/kanban/attachments/t_1d79f8ff/INTEGRATION.md`

_Importance: 7 · Confidence: 1_
