---
type: file_edit
title: Update agentmemory-hermes-integration documentation
description: Documenting breaking changes in /agentmemory/export API v0.9.33
resource: agentmemory://observation/obs_mxomnlp9_02e5b35771a3
tags: ["API breaking changes", "pagination", "direct file-based store read", "stale build trap", "JSONDecoder.raw_decode", "file_edit"]
timestamp: 2026-12-15T11:37:48.189070+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 7
confidence: 1
---
# Summary

Updated the integration documentation to reflect a major breaking change in the agentmemory export API. The API shifted from POST to GET with query-string paging, and the mirroring script was updated to prioritize direct disk access for efficiency.

## Facts
- api::export changed from POST to GET-only in v0.9.33
- Responses are now inline and frame-guarded at ~60 MiB; larger requests return 413
- Paging moved to query string: ?collections=sessions&maxSessions=N&offset=M
- mirror-okf.sh now implements a direct file-based store read (iii files) as primary to bypass HTTP paging limits
- Direct store read parses JSON objects from ~/data/agentmemory/data/state_store.db/mem%3A<scope>.bin
- Stale build pitfall: must ensure dist/index.mjs start time is later than build mtime to avoid serving old API shapes

## Concepts
- API breaking changes
- pagination
- direct file-based store read
- stale build trap
- JSONDecoder.raw_decode

## Files
- `agentmemory-hermes-integration`

_Importance: 7 · Confidence: 1_
