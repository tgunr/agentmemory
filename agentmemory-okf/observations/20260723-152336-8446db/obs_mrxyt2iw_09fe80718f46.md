---
type: FileRead
title: Read API trigger definitions
description: Examining /Volumes/AI/agentmemory/src/triggers/api.ts
resource: agentmemory://observation/obs_mrxyt2iw_09fe80718f46
tags: ["HTTP triggers", "API routing", "SDK function registration", "middleware authentication", "fileread"]
timestamp: 2026-07-23T20:29:40.227219+00:00
source: agentmemory
session_id: 20260723_152336_8446db
importance: 5
confidence: 1
---
# Summary

The user read a portion of the API trigger registration file to understand the available HTTP endpoints and their underlying function mappings. This reveals how external HTTP requests are mapped to internal SDK function calls for managing actions and edges.

## Facts
- The file defines HTTP triggers for action management via an SDK.
- Registered endpoints include: POST /agentmemory/actions (create), POST /agentmemory/actions/update (update), GET /agentmemory/actions (list), GET /agentmemory/actions/get (get), and POST /agentmemory/actions/edges (edge creation).
- Functions utilize a `checkAuth` mechanism and proxy requests to internal `mem::` function IDs via `sdk.trigger`.
- Endpoint `api::action-update` expects `actionId`, `status`, `title`, `description`, `priority`, and `result` in the request body.

## Concepts
- HTTP triggers
- API routing
- SDK function registration
- middleware authentication

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 5 · Confidence: 1_
