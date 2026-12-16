---
type: Error
title: NextCloud calendar_list_events failed
description: Invalid date format in MCP tool call
resource: agentmemory://observation/obs_mvyo9n58_87fff732e767
tags: ["ISO 8601 date format", "NextCloud API", "MCP error handling", "error"]
timestamp: 2026-11-02T03:01:13.192037+00:00
source: agentmemory
session_id: local-2c9a62733df7a73a0669d332ea1dd15a88ae0292b428e14d7becc9571c7b2faf
importance: 3
confidence: 1
---
# Summary

The attempt to list NextCloud calendar events failed because the date strings provided did not include a UTC offset or the 'Z' indicator. This caused an MCPError during the tool execution. Future calls must use compliant ISO 8601 strings.

## Facts
- Tool: mcp__NextCloud__calendar_list_events
- Calendar path: /remote.php/dav/calendars/davec/personal/
- Error: expected ISO date or date-time with Z or offset
- Input dates '2026-11-02T00:00:00' lacked timezone offset or 'Z' suffix

## Concepts
- ISO 8601 date format
- NextCloud API
- MCP error handling

_Importance: 3 · Confidence: 1_
