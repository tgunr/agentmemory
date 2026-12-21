---
type: Error
title: desktop_commander search failed: missing required "pattern" argument
description: MCP tool call rejected before invocation for schema violation
resource: agentmemory://observation/obs_mt79rvym_a35ec7947a7a
tags: ["MCP tool call schema validation", "desktop_commander search", "required argument pattern", "file search tool", "error"]
timestamp: 2026-08-24T13:26:18.761782+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 2
confidence: 1
---
# Summary

A search for files matching *tg14* under /Users/davec was attempted via the desktop_commander MCP search tool, but validation rejected the call because the required "pattern" argument was omitted (only "filePattern" was provided). No search was performed; the fix is to retry with a valid "pattern" value in the arguments.

## Facts
- Called mcp__desktop_commander__start_search with arguments: path="/Users/davec", filePattern="*tg14*", searchType="files".
- Error: missing required argument(s) "pattern"; the tool was NOT invoked.
- Schema requires both "path" and "pattern" (additionalProperties: false).
- Optional params available: filePattern, ignoreCase (default true), maxResults, includeHidden (default false), contextLines (default 5), timeout_ms, earlyTermination, literalSearch (default false), origin (ui|llm).
- searchType enum is "files" or "content", default "files".
- Remedy: retry with arguments matching schema, supplying "pattern" instead of / in addition to "filePattern".

## Concepts
- MCP tool call schema validation
- desktop_commander search
- required argument pattern
- file search tool

## Files
- `/Users/davec`

_Importance: 2 · Confidence: 1_
