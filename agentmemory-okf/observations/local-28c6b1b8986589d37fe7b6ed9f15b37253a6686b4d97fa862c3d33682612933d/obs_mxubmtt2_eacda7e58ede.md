---
type: FileRead
title: PopClip to Hermes integration contract
description: Contract-only document defining PopClip action transport and Hermes API server behavior
resource: agentmemory://observation/obs_mxubmtt2_eacda7e58ede
tags: ["PopClip JavaScript action", "Hermes API server", "OpenAI-compatible HTTP API", "bearer token authentication", "X-Hermes-Session-Key", "gateway platform", "deep links", "fileread"]
timestamp: 2026-12-19T11:15:53.318522+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 8
confidence: 1
---
# Summary

The document specifies an integration contract between PopClip actions and the Hermes API server, including transport, endpoints, auth, session handling, and selection behavior. It records that the Hermes API server is not yet enabled on the host, so implementation must account for a deployment step rather than assuming availability.

## Facts
- Transport is a PopClip JavaScript action using bundled axios over PopClip XMLHttpRequest, not a shell script or URL action.
- Default action is send: fire-and-forget POST to {base}/v1/runs returns 202 immediately; ask is synchronous via POST {base}/v1/chat/completions.
- Auth uses Authorization: Bearer API_SERVER_KEY, with no cookies, OAuth, or query-string tokens.
- Conversation identity uses X-Hermes-Session-Key header or session_id body; both configurable, and empty means a new conversation per invocation.
- Selection source is popclip.input.text, falling back to pasteboard.text when empty if fallback is enabled, otherwise error.
- Items marked configurable are settings, not decisions; everything else is a decision made by the contract.
- Hermes API server defaults to 127.0.0.1:8642 and is not currently enabled; nothing listens on 8642 and the gateway log last API-server line is API server stopped.
- Enabling requires API_SERVER_ENABLED=true and API_SERVER_KEY in ~/.hermes/.env or profile .env, then hermes gateway restart; host and port are configurable via API_SERVER_HOST and API_SERVER_PORT, and CORS origins are unnecessary because PopClip is not a browser.
- Per-profile routing uses /p/<profile>/v1/... and each profile must present its own API_SERVER_KEY.
- hermes:// is registered only by Hermes Desktop via apps/desktop/electron/main.ts and deep-link-protocol.ts; dev builds use hermes-dev://; hermes:// is not a chat-ingest channel for arbitrary text today.

## Concepts
- PopClip JavaScript action
- Hermes API server
- OpenAI-compatible HTTP API
- bearer token authentication
- X-Hermes-Session-Key
- gateway platform
- deep links

## Files
- `gateway/platforms/api_server.py`
- `~/.hermes/.env`
- `~/.hermes/config.yaml`
- `apps/desktop/electron/main.ts`

_Importance: 8 · Confidence: 1_
