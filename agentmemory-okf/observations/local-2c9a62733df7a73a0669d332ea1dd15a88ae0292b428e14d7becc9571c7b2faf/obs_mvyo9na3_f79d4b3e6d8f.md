---
type: Error
title: NextCloud calendar_list_events failed
description: Invalid date format provided to MCP tool
resource: agentmemory://observation/obs_mvyo9na3_f79d4b3e6d8f
tags: ["ISO 8601", "NextCloud API", "MCP error handling", "error"]
timestamp: 2026-11-02T03:01:13.368495+00:00
source: agentmemory
session_id: local-2c9a62733df7a73a0669d332ea1dd15a88ae0292b428e14d7becc9571c7b2faf
importance: 3
confidence: 1
---
# Summary

The attempt to list calendar events failed because the 'from' parameter lacked a timezone offset or the 'Z' suffix. The tool requires a strictly compliant ISO date-time string.

## Facts
- Tool: mcp__NextCloud__calendar_list_events
- Calendar path: /remote.php/dav/calendars/davec/personal/
- Error: from: expected ISO date or date-time with Z or offset

## Concepts
- ISO 8601
- NextCloud API
- MCP error handling

_Importance: 3 · Confidence: 1_
