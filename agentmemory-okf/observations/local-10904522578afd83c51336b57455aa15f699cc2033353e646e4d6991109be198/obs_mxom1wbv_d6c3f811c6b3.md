---
type: CommandRun
title: Verify agentmemory service status and API behavior
description: Diagnostic check of credentials, API endpoints, and service version
resource: agentmemory://observation/obs_mxom1wbv_d6c3f811c6b3
tags: ["HTTP 413 Payload Too Large", "HTTP 405 Method Not Allowed", "API pagination", "service versioning", "commandrun"]
timestamp: 2026-12-15T11:20:55.531272+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

The user ran a diagnostic script to verify the agentmemory service. The results show that the export endpoint requires pagination due to size limits and that the POST method is not supported on the export route.

## Facts
- AGENTMEMORY_SECRET is consistent across .env entries.
- POST /agentmemory/export returns HTTP 405 (Method Not Allowed).
- GET /agentmemory/export returns HTTP 413 (Payload Too Large) due to 60 MiB limit.
- Service version is 0.9.33.
- Two versions of index.mjs exist: one in ~/MCP_Local/ and one in /Volumes/AI/.

## Concepts
- HTTP 413 Payload Too Large
- HTTP 405 Method Not Allowed
- API pagination
- service versioning

## Files
- `~/.agentmemory/.env`
- `~/MCP_Local/agentmemory/package.json`
- `~/MCP_Local/agentmemory/dist/index.mjs`
- `/Volumes/AI/agentmemory/dist/index.mjs`

_Importance: 5 · Confidence: 1_
