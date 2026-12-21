---
type: discovery
title: Listed NextCloud calendars for user davec
description: NextCloud calendar_list_calendars returned two calendars
resource: agentmemory://observation/obs_mwdm8lxe_d239aec9d1bb
tags: ["NextCloud calendars", "CalDAV", "calendar listing", "NextCloud 日历", "MCP tool call", "discovery"]
timestamp: 2026-11-12T14:00:58.368231+00:00
source: agentmemory
session_id: local-aa984cfd933ac53ee3216315035c0eb0ac2e7c81d43d6da9912e339a5052a2d1
importance: 3
confidence: 1
---
# Summary

The NextCloud calendar tool enumerated the CalDAV calendars for user davec, returning Personal (writable) and Contact birthdays (read-only). This establishes that "Personal" is the only calendar suitable for event creation or modification; birthday events cannot be written to.

## Facts
- Calendar "Personal" at /remote.php/dav/calendars/davec/personal/ — owner davec, writable: true
- Calendar "Contact birthdays" at /remote.php/dav/calendars/davec/contact_birthdays/ — owner davec, writable: false
- Only "Personal" is writable, so it is the sole target for creating/editing events
- Tool call was mcp__NextCloud__calendar_list_calendars with empty input

## Concepts
- NextCloud calendars
- CalDAV
- calendar listing
- NextCloud 日历
- MCP tool call

_Importance: 3 · Confidence: 1_
