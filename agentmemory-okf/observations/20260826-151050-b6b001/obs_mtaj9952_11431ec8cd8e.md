---
type: FileRead
title: Read agentmemory MCP tool schemas (standalone bundle)
description: Lines 270-329 of dist/standalone.mjs: memory tool input schemas and project scoping rules
resource: agentmemory://observation/obs_mtaj9952_11431ec8cd8e
tags: ["MCP server tool schemas", "agentmemory memory persistence", "memory_save tool schema", "project scoping identifier", "memory_file_history", "memory_patterns", "memory_sessions", "memory_smart_search", "fileread"]
timestamp: 2026-08-26T20:15:04.067212+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 3
confidence: 1
---
# Summary

The agent inspected the bundled standalone build of the agentmemory MCP server to confirm the exact tool schemas, particularly the memory_save project parameter and the history/patterns/session tools. This matters because project scoping is documented as requiring a stable canonical identifier rather than a path, so passing filesystem paths could silently break memory retrieval across machines.

## Facts
- Read /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs lines 270-329 (offset 270, limit 60); file is 1780 lines total and 49690 bytes, with truncated output and a continuation hint at offset=330.
- memory_save schema includes properties: content (required), type (string; described as Memory type: pattern, preference, architecture, bug, workflow, or fact), concepts (comma-separated key concepts), files (comma-separated relevant file paths), and project (string; must be a stable canonical project identifier such as a slug, UUID, or registry key matching the value used when the session started, explicitly not a filesystem path or ad-hoc display name because those change across machines and silently break project scoping).
- memory_save inputSchema required array is only ["content"].
- memory_file_history takes files (comma-separated file paths) and optional sessionId (current session ID to exclude); required is ["files"].
- memory_patterns detects recurring patterns across sessions and takes a project path to analyze.
- memory_sessions lists recent sessions with status and observation counts and takes no properties.
- memory_smart_search schema begins at line 328 but its definition was cut off by the read limit.

## Concepts
- MCP server tool schemas
- agentmemory memory persistence
- memory_save tool schema
- project scoping identifier
- memory_file_history
- memory_patterns
- memory_sessions
- memory_smart_search

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 3 · Confidence: 1_
