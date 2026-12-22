---
type: CommandRun
title: Query agentmemory facets API for grok_bucket=leveler memories
description: Python script POST to localhost:3111/agentmemory/facets/query returned an API error
resource: agentmemory://observation/obs_mthli359_5747a0eef003
tags: ["agentmemory API", "facets query endpoint", "HTTP POST with Bearer token", "Python urllib", "grok_bucket dimension filter", "commandrun"]
timestamp: 2026-08-31T18:52:18.663994+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 3
confidence: 1
---
# Summary

The agent attempted to query its agentmemory memory store filtered by grok_bucket=leveler, but the facets/query endpoint rejected the request because a matchAll or matchAny clause is required alongside dimensions. This means the query parameters need to be revised before results can be retrieved.

## Facts
- Script reads the AGENTMEMORY_SECRET from ~/.agentmemory/.env and sends a Bearer token authorization header to http://localhost:3111/agentmemory/facets/query
- Request payload was {"targetType":"memory","dimensions":{"grok_bucket":"leveler"}}
- API response: error "at least one of matchAll or matchAny is required", success False
- Shell exit code was 0 despite the API returning an error

## Concepts
- agentmemory API
- facets query endpoint
- HTTP POST with Bearer token
- Python urllib
- grok_bucket dimension filter

## Files
- `~/.agentmemory/.env`

_Importance: 3 · Confidence: 1_
