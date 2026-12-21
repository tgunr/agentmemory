---
type: discovery
title: Tool schemas for iMCP calendar/reminders/location and Apple Mail
description: tool_describe call listing five MCP tools before use
resource: agentmemory://observation/obs_mxkhg7yr_78517e87b21a
tags: ["MCP tool schema discovery", "calendar events", "reminders", "location", "Apple Mail", "iMCP server", "discovery"]
timestamp: 2026-12-12T14:01:01.011959+00:00
source: agentmemory
session_id: local-ec10e594fafcb1eaa922ad57d9eb3c35ca34b01c639f87328d49f88cfb4201fa
importance: 2
confidence: 1
---
# Summary

The agent invoked tool_describe to inspect the schemas of five MCP tools spanning calendar, reminders, location, and Apple Mail before executing a task. The response confirmed available read/search/send operations, though the mail parameters were cut off in the truncated output.

## Facts
- mcp__iMCP__events_fetch retrieves calendar events with optional filters: start/end date-time (local if timezone omitted), calendars array, query text search, availability enum (busy/free/tentative/unavailable), status enum (none/tentative/confirmed/canceled), isRecurring, hasAlarms, includeAllDay default true
- mcp__iMCP__calendars_list lists available calendars with no parameters
- mcp__iMCP__location_current returns the user's current location with no parameters
- mcp__iMCP__reminders_fetch retrieves reminders with completed boolean, start/end range, lists array, and query text search
- mcp__apple_mcp__mail supports operations unread, search, send, mailboxes, and accounts, with optional account and mailbox parameters
- The tool schema output was truncated after the mail parameter definitions

## Concepts
- MCP tool schema discovery
- calendar events
- reminders
- location
- Apple Mail
- iMCP server

_Importance: 2 · Confidence: 1_
