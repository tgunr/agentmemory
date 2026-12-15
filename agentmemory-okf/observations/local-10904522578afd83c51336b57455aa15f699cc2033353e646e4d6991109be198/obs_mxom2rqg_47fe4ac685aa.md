---
type: CommandRun
title: Search for export functions and state properties
description: Analyzing codebase for export logic and state management variables
resource: agentmemory://observation/obs_mxom2rqg_47fe4ac685aa
tags: ["function export", "state management", "MCP tools registry", "export-import logic", "commandrun"]
timestamp: 2026-12-15T11:21:36.232914+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 4
confidence: 1
---
# Summary

The user executed a multi-part grep command to locate export-related functions and specific state properties like 'stoppedAt' and 'maxSessions'. This helps map out how the agent manages memory exports and session limits.

## Facts
- Found imports for registerExportImportFunction and registerObsidianExportFunction in src/index.ts
- Found usage of 'stoppedAt' in src/functions/export-import.ts at line 172
- Identified relevant files for export logic: src/functions/export-import.ts, src/mcp/server.ts, and src/triggers/api.ts

## Concepts
- function export
- state management
- MCP tools registry
- export-import logic

## Files
- `src/index.ts`
- `src/functions/export-import.ts`
- `src/triggers/api.ts`
- `src/mcp/tools-registry.ts`
- `src/mcp/standalone.ts`
- `src/mcp/server.ts`

_Importance: 4 · Confidence: 1_
