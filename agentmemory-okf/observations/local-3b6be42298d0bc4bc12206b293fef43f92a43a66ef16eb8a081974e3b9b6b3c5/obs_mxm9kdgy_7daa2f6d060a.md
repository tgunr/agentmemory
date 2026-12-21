---
type: Search
title: Inspect Hermes backend fetch proxy and /api/model/info usages
description: Read electron/main.ts request logic and grep for /api/model/info references
resource: agentmemory://observation/obs_mxm9kdgy_7daa2f6d060a
tags: ["Electron net.request", "cookie mirroring", "OAuth session cookies", "request timeout handling", "Hermes backend proxy", "search"]
timestamp: 2026-12-13T19:55:50.194193+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

The terminal command read the Electron main process HTTP fetch wrapper and searched for /api/model/info references. This matters for understanding how the Hermes desktop app proxies backend requests (cookie mirroring, OAuth session wiring, timeouts) and where the model info endpoint is defined and consumed. It supports future changes to connection config or model context-length probing.

## Facts
- electron/main.ts around lines 7030-7095 implements a Hermes backend HTTP request helper using electronNet.request with useSessionCookies: true and redirect: 'follow'.
- It rejects non-http/https URLs ("Unsupported Hermes backend URL protocol").
- It serializes JSON bodies via serializeJsonBody and applies a timeout via resolveTimeoutMs(options.timeoutMs, DEFAULT_FETCH_TIMEOUT_MS), aborting the request and rejecting with "Timed out connecting to Hermes backend after ${timeoutMs}ms".
- Mirror cookies from remoteSessionCookies.cookieHeaderFor(partition, url) are added only if no explicit Cookie/cookie header was supplied by the caller; recovery deletes from jar and mirror via noteSent(explicit, own).
- Response handling delegates to wireOauthSessionResponse, which records Set-Cookie via remoteSessionCookies.record(partition, url, setCookie).
- grep for "api/model/info" found matches in src/app/settings/model-settings.tsx:856, src/api/models.ts lines 14 and 23 (path '/api/model/info'), and electron/connection-config.ts:739 ('GET /api/model/info').

## Concepts
- Electron net.request
- cookie mirroring
- OAuth session cookies
- request timeout handling
- Hermes backend proxy

## Files
- `~/.hermes/hermes-agent/apps/desktop/electron/main.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/model-settings.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/api/models.ts`
- `~/.hermes/hermes-agent/apps/desktop/electron/connection-config.ts`

_Importance: 3 · Confidence: 1_
