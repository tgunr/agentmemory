---
type: FileRead
title: Read API triggers implementation
description: Examining /agentmemory/profile and /agentmemory/export endpoints
resource: agentmemory://observation/obs_mxom2rff_02ce6e06aad5
tags: ["API triggers", "pagination", "query parameter mapping", "HTTP timeout mitigation", "TypeScript", "fileread"]
timestamp: 2026-12-15T11:21:35.835189+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 4
confidence: 1
---
# Summary

The user inspected the implementation of HTTP triggers in the agentmemory API. The code reveals how query parameters are mapped to internal function payloads, specifically noting a fix for timeout issues in the export functionality via pagination.

## Facts
- The `api::profile` function triggers `mem::profile` with project and refresh parameters.
- The `api::export` function has been updated to pass through query-string pagination (maxSessions, offset, collectionLimit, etc.) to `mem::export`.
- Pagination was added to `api::export` to prevent engine invocation timeouts when handling large corpora.
- If `mem::export` returns an oversized response, the API returns a 413 status code.

## Concepts
- API triggers
- pagination
- query parameter mapping
- HTTP timeout mitigation
- TypeScript

## Files
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`

_Importance: 4 · Confidence: 1_
