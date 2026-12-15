---
type: CommandRun
title: Inspect agentmemory export API and response limits
description: Testing the /agentmemory/export endpoint via curl
resource: agentmemory://observation/obs_mxom2kkq_d2017cb460cc
tags: ["API pagination", "HTTP 413 Request Entity Too Large", "transport message limits", "data export", "commandrun"]
timestamp: 2026-12-15T11:21:26.954135+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

The agent attempted to export session data but hit a 60 MiB transport limit, causing a 413 error. This investigation confirms the existence of the export route and the specific pagination parameters needed to bypass the size constraint.

## Facts
- The GET /agentmemory/export endpoint returned a 413 error.
- The error message indicates a 60 MiB engine transport message limit.
- Response payload contains keys: bytes, error, limitBytes, oversized, stoppedAt, success.
- The API suggests using ?maxSessions, ?offset, ?collectionLimit, or ?collections to narrow results.
- The route /agentmemory/export is confirmed in ~/MCP_Local/agentmemory/dist/index.mjs.

## Concepts
- API pagination
- HTTP 413 Request Entity Too Large
- transport message limits
- data export

## Files
- `~/MCP_Local/agentmemory/dist/index.mjs`
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
