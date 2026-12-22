---
type: CommandRun
title: Unauthorized agent memory consolidation API call
description: POST /agentmemory/consolidate-pipeline returned unauthorized error
resource: agentmemory://observation/obs_mrxfb1pt_c73e846bb6e9
tags: ["Bearer token authentication", "HTTP 401 unauthorized", "agent memory pipeline consolidation", "commandrun"]
timestamp: 2026-07-23T11:23:46.670460+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 4
confidence: 1
---
# Summary

The agent attempted to force a semantic consolidation of the agent memory pipeline via a local REST API, but the request was rejected with an unauthorized error. The bearer token was either missing, expired, or invalid, indicating an authentication configuration issue.

## Facts
- Executed curl POST to http://localhost:3111/agentmemory/consolidate-pipeline with Authorization Bearer token
- Request body included tier=semantic and force=true
- Server responded with {"error": "unauthorized"}
- Shell exit code was 0 despite the API returning an error

## Concepts
- Bearer token authentication
- HTTP 401 unauthorized
- agent memory pipeline consolidation

_Importance: 4 · Confidence: 1_
