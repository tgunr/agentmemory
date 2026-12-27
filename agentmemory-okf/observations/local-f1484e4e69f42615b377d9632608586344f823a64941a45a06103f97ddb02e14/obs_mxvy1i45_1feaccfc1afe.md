---
type: FileRead
title: Read export-import.ts (lines 1-80)
description: Inspected mem::export registration and pagination setup
resource: agentmemory://observation/obs_mxvy1i45_1feaccfc1afe
tags: ["export pagination", "KV state listing", "session observations", "fileread"]
timestamp: 2026-12-20T14:30:55.732722+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 3
confidence: 1
---
# Summary

The read covers the beginning of the export/import module, showing its type imports and the start of mem::export. The function supports bounded session pagination, gathers observations per session, and resolves project profiles for the paginated session set.

## Facts
- File path: /Volumes/AI/agentmemory/src/functions/export-import.ts
- Imports Session, CompressedObservation, Memory, SessionSummary, ProjectProfile, ExportData, graph/action/routine/sentinel/sketch/crystal/facet/lesson/insight types, ExportPagination, and AccessLogExport
- registerExportImportFunction registers sdk function "mem::export"
- maxSessions is capped at 1000 and offset defaults to 0 when valid
- Sessions are sliced for pagination; memories and summaries are listed globally
- Observations are fetched per paginated session and stored by sessionId when nonempty
- Project profiles are fetched for unique projects among paginated sessions

## Concepts
- export pagination
- KV state listing
- session observations

## Files
- `/Volumes/AI/agentmemory/src/functions/export-import.ts`

_Importance: 3 · Confidence: 1_
