---
type: Error
title: File edit failed: patch mismatch
description: Failed to apply patch to 'hermes-cron' due to string mismatch
resource: agentmemory://observation/obs_mxomnfwv_60b7c9c1a9fc
tags: ["API breaking change", "REST API paging", "file-based state store", "patch mismatch", "error"]
timestamp: 2026-12-15T11:37:40.687836+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

An attempt to update the 'hermes-cron' documentation with critical API changes for agentmemory failed because the `old_string` provided in the patch operation did not match the current file content. This prevents the documentation from reflecting the transition from POST to GET-only for the export API and the new paging mechanism.

## Facts
- Tool call `patch` on 'hermes-cron' failed with error: "Could not find a match for old_string in the file"
- The intended change was to update documentation regarding the `/agentmemory/export` API change in v0.9.33
- The new API specification: GET-only, inline responses, frame-guarded at ~60 MiB, and query-string based paging
- The deployment fix involves `mirror-okf.sh` reading the iii file-based store directly

## Concepts
- API breaking change
- REST API paging
- file-based state store
- patch mismatch

## Files
- `hermes-cron`

_Importance: 5 · Confidence: 1_
