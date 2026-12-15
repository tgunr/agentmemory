---
type: Error
title: Tool call validation failed: mcp__NextCloud__calendar_list_events
description: Incorrect parameter names used for NextCloud calendar event listing
resource: agentmemory://observation/obs_mvyo9ieh_68b2da721c9a
tags: ["parameter validation error", "NextCloud API", "ISO date format", "error"]
timestamp: 2026-11-02T03:01:07.048476+00:00
source: agentmemory
session_id: local-2c9a62733df7a73a0669d332ea1dd15a88ae0292b428e14d7becc9571c7b2faf
importance: 3
confidence: 1
---
# Summary

The attempt to list NextCloud calendar events failed because the agent provided 'start' and 'end' arguments instead of the required 'from' and 'to' arguments. This requires a correction in the next tool call to match the defined schema.

## Facts
- Tool 'mcp__NextCloud__calendar_list_events' failed due to invalid arguments.
- Input used 'start' and 'end' as parameter keys.
- Expected parameter keys are 'from' (start ISO date) and 'to' (end ISO date).
- Schema enforces 'additionalProperties: false'.

## Concepts
- parameter validation error
- NextCloud API
- ISO date format

_Importance: 3 · Confidence: 1_
