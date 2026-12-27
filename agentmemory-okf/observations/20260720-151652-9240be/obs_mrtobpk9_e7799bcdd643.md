---
type: CommandRun
title: Semantic consolidation request to local REST API returned unauthorized
description: Direct POST to http://127.0.0.1:3111/agentmemory/consolidate-pipeline with tier=semantic, force=true; subsequent GET /agentmemory/semantic?limit=5 also unauthorized
resource: agentmemory://observation/obs_mrtobpk9_e7799bcdd643
tags: ["agentmemory consolidation pipeline", "semantic tier", "REST API authentication / unauthorized error", "curl localhost proxy bypass", "commandrun"]
timestamp: 2026-07-20T20:25:09.413496+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

The agent tried to trigger semantic-tier memory consolidation directly on the local REST port instead of through the proxy, expecting to avoid a 10-second timeout. Both the consolidation POST and the semantic scope GET were rejected with an unauthorized error, so no consolidation ran and the semantic memory scope could not be inspected. The likely cause is missing or invalid credentials on the REST endpoint, which needs to be addressed before the pipeline can execute.

## Facts
- Target base URL was http://127.0.0.1:3111 (local REST port), intended to bypass a 10-second proxy cap and run the semantic tier directly.
- POST /agentmemory/consolidate-pipeline with JSON body {"tier":"semantic","force":true} returned {"error":"unauthorized"}.
- GET /agentmemory/semantic?limit=5 also returned {"error":"unauthorized"}.
- Shell exit code was 0 because curl itself succeeded; the HTTP-level auth failure was not reflected in the exit status.
- Response payloads were tiny (under 700/400 chars), so the full error body was just the unauthorized message with no hints.
- No Authorization header or API key was included in the curl requests, consistent with the auth rejection.

## Concepts
- agentmemory consolidation pipeline
- semantic tier
- REST API authentication / unauthorized error
- curl localhost proxy bypass

_Importance: 3 · Confidence: 1_
