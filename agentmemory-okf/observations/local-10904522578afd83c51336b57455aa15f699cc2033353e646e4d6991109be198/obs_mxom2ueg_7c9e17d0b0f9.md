---
type: FileRead
title: Read export-import.ts source
description: Examining data migration and orchestration logic
resource: agentmemory://observation/obs_mxom2ueg_7c9e17d0b0f9
tags: ["chunked processing", "concurrency control", "data migration", "bounded concurrency", "TypeScript", "fileread"]
timestamp: 2026-12-15T11:21:39.688403+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

The user read the source code for the export/import functionality. This file contains critical orchestration logic for managing large-scale state migrations, specifically using chunked execution to avoid timeouts when handling up to 500k observations.

## Facts
- Uses a chunked processing pattern (IMPORT_CHUNK_SIZE = 20) to prevent function timeouts during large imports.
- Implements `runChunked` using `Promise.allSettled` to balance parallelism with reliability.
- Handles diverse data types including Session, Memory, ProjectProfile, and various graph structures.
- Integrates with `keyed-mutex` for concurrency control and `frame-guard` for payload size validation.

## Concepts
- chunked processing
- concurrency control
- data migration
- bounded concurrency
- TypeScript

## Files
- `/Users/davec/MCP_Local/agentmemory/src/functions/export-import.ts`

_Importance: 5 · Confidence: 1_
