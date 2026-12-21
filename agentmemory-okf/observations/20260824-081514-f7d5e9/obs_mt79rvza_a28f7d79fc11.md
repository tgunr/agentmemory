---
type: Error
title: start_search failed: missing required 'pattern' argument
description: desktop_commander MCP search tool rejected call that used filePattern instead of pattern
resource: agentmemory://observation/obs_mt79rvza_a28f7d79fc11
tags: ["MCP tool call validation", "file search", "JSON schema required parameters", "desktop_commander", "tool argument error", "error"]
timestamp: 2026-08-24T13:26:18.786481+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 2
confidence: 1
---
# Summary

The agent attempted to search for files matching "*tg27*" under /Users/davec using the desktop_commander MCP start_search tool, but supplied only filePattern without the required pattern argument, so the search never executed. The returned schema clarifies that both path and pattern are mandatory, meaning a retry should pass pattern (for example "*tg27*") and optionally retain filePattern as an additional filter.

## Facts
- Tool invoked: mcp__desktop_commander__start_search with arguments {"filePattern": "*tg27*", "path": "/Users/davec", "searchType": "files"}
- Error: missing required argument(s): pattern; the tool was NOT invoked
- Required parameters per schema: path and pattern (additionalProperties: false)
- Optional parameters: searchType (enum "files"|"content", default "files"), filePattern, ignoreCase (default true), maxResults, includeHidden (default false), contextLines (default 5), timeout_ms, earlyTermination, literalSearch (default false), origin (enum "ui"|"llm")
- Remedy: retry with a 'pattern' argument matching the schema; filePattern is only a filter, not the search term

## Concepts
- MCP tool call validation
- file search
- JSON schema required parameters
- desktop_commander
- tool argument error

## Files
- `/Users/davec`

_Importance: 2 · Confidence: 1_
