---
type: Search
title: Search for export-related patterns
description: Searching for 'ExportData', 'totalSessions', and 'exportData' across TypeScript files
resource: agentmemory://observation/obs_mt5kay6e_ab96d81c7212
tags: ["data export", "Zod schema validation", "TypeScript interfaces", "API request validation", "search"]
timestamp: 2026-08-23T08:45:31.907863+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

The search identified the data structures and implementation logic for the export functionality. It spans schema validation, type definitions, core business logic, and API integration points.

## Facts
- Found 17 matches across multiple files in src directory
- ExportData schema is defined in src/eval/schemas.ts using Zod
- ExportData interface is defined in src/types.ts
- Core export logic resides in src/functions/export-import.ts
- API endpoint in src/triggers/api.ts expects exportData in the request body

## Concepts
- data export
- Zod schema validation
- TypeScript interfaces
- API request validation

## Files
- `/Users/davec/MCP_Local/agentmemory/src/eval/schemas.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/export-import.ts`
- `/Users/davec/MCP_Local/agentmemory/src/types.ts`
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`

_Importance: 5 · Confidence: 1_
