---
type: FileRead
title: Read api::export and api::import endpoint implementations
description: Inspected /Volumes/AI/agentmemory/src/triggers/api.ts via grep
resource: agentmemory://observation/obs_mxvy1b3q_ed6de69378b4
tags: ["HTTP API pagination", "memory export/import", "iii engine trigger", "fileread"]
timestamp: 2026-12-20T14:30:46.641931+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 3
confidence: 1
---
# Summary

Inspected the export/import trigger handlers. The export endpoint now forwards maxSessions and offset query parameters to mem::export to allow chunked exports and avoid engine invocation timeouts on large corpora. The import endpoint validates exportData presence and delegates to mem::import.

## Facts
- File: /Volumes/AI/agentmemory/src/triggers/api.ts, lines 1360-1415
- api::export is an HTTP GET endpoint at /agentmemory/export, protected by checkAuth
- Supports query params maxSessions (positive integer) and offset (non-negative integer) for pagination into mem::export
- Previously hardcoded empty payload, causing timeout on large corpora; now passes through pagination
- api::import is an HTTP POST endpoint at /agentmemory/import requiring body.exportData, optional strategy merge/replace/skip

## Concepts
- HTTP API pagination
- memory export/import
- iii engine trigger

## Files
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 3 · Confidence: 1_
