---
type: Error
title: File patch failed: old_string mismatch
description: Failed to update agentmemory-hermes-integration documentation
resource: agentmemory://observation/obs_mxomn87t_7b45c4523d9a
tags: ["API breaking change", "JSON streaming/parsing", "file-based state store", "patch mismatch", "GET-only API", "error"]
timestamp: 2026-12-15T11:37:30.713533+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 6
confidence: 1
---
# Summary

An attempt to update the documentation for the agentmemory export API failed due to a mismatch in the expected search string. The documentation update is necessary to reflect critical architectural changes in the export API (transition from POST to GET and direct file-store access).

## Facts
- The `patch` operation on 'hermes-cron' failed because the `old_string` could not be found in the file.
- The `agentmemory/export` API changed in v0.9.33: it is now GET-only, uses query string paging, and has a ~60 MiB frame limit.
- A new optimized retrieval method involves reading the iii file-based store directly from `~/data/agentmemory/data/state_store.db/mem%3A<scope>.bin` using `JSONDecoder.raw_decode`.
- The previous patch attempt tried to replace an outdated 2026-08-23 fix description with the new v0.9.33 specification.

## Concepts
- API breaking change
- JSON streaming/parsing
- file-based state store
- patch mismatch
- GET-only API

## Files
- `hermes-cron`

_Importance: 6 · Confidence: 1_
