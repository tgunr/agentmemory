---
type: file_write
title: Wrote Abacus.AI API reference doc to api-access skill
description: Documents base URL, apiKey header auth, and 404-vs-403 failure diagnosis
resource: agentmemory://observation/obs_mthh69ud_e761dad42180
tags: ["API authentication", "apiKey header", "HTTP 403 vs 404 diagnosis", "Abacus.AI API", "API key management", "REST endpoint troubleshooting", "file_write"]
timestamp: 2026-08-31T16:51:09.010667+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 6
confidence: 1
---
# Summary

Recorded a reference doc for the api-access skill capturing empirically verified Abacus.AI API details: the /api/v1/ base URL and apiKey header auth. The doc emphasizes the load-bearing 404-HTML vs 403-JSON split for diagnosing failures and lists rejected auth variants so future attempts aren't repeated.

## Facts
- Base URL: https://api.abacus.ai/api/v1/
- Auth: send API key in an `apiKey` header (e.g. curl -H "apiKey: $KEY" https://api.abacus.ai/api/v1/listProjects)
- Keys generated in Abacus web console → API Keys Dashboard → "Generate new API Key"
- 404 + HTML (marketing site, "Super Assistant") means wrong path — api.abacus.ai serves the marketing site on unknown routes; auth is not checked first
- 403 + {"success": false, "error": "Invalid API Key", "errorType": "GenericPermissionDeniedError"} means correct path, bad/revoked/expired key
- 403 + {"title": "403 Forbidden"} indicates wrong header style or wrong method on a valid path
- Tested and rejected auth variants against /api/v1/listProjects: Authorization: Bearer, ?apiKey= query param, X-Abacus-ApiKey header, api-key header, POST JSON body {apiKey: ...} — all 403
- `s2_`-prefixed values may be session tokens or stale, not guaranteed valid API keys; regenerate from console rather than looping on variants
- User stores the key in Apple Notes under note `ABACUS_API_KEY`
- api.abacus.co (Swiss ERP, 302) and abacus.ch are a different company — only abacus.ai relevant
- Verified empirically 2026-08 via live curl probes
- File written to /Users/davec/.hermes/skills/integrations/api-access/references/abacus-ai.md

## Concepts
- API authentication
- apiKey header
- HTTP 403 vs 404 diagnosis
- Abacus.AI API
- API key management
- REST endpoint troubleshooting

## Files
- `/Users/davec/.hermes/skills/integrations/api-access/references/abacus-ai.md`

_Importance: 6 · Confidence: 1_
