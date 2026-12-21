---
type: discovery
title: Described 5 Nextcloud MCP tools: calendar, tasks, and mail
description: Retrieved parameter schemas for Nextcloud calendar/tasks/mail list tools
resource: agentmemory://observation/obs_mvzbu17s_97c3ca2135c6
tags: ["Nextcloud MCP tools", "calendar_list_events", "tasks_list_tasks", "VTODO tasks", "tool schema discovery", "pagination offset/limit", "discovery"]
timestamp: 2026-11-02T14:00:55.714395+00:00
source: agentmemory
session_id: local-b2dcb2f537fa00bc626b3d85c154de6590c84951127b801d9e48c0c3cf23a913
importance: 3
confidence: 1
---
# Summary

The agent queried the tool registry for the Nextcloud MCP calendar, tasks, and mail listing tools. The returned schemas confirm that listing calendars and mail accounts requires no arguments, while listing events takes an optional calendar path and ISO date range (default next 7 days), and listing tasks requires a calendar path with optional completion, category, parent, limit, and offset filters. This establishes the correct invocation signatures for later Nextcloud data retrieval.

## Facts
- mcp__NextCloud__calendar_list_calendars: no parameters; lists calendars visible to the user.
- mcp__NextCloud__calendar_list_events: optional params calendar (1-1024 chars, calendar path), from (ISO date, 10-40 chars), to (ISO date, 10-40 chars); defaults to the next 7 days.
- mcp__NextCloud__tasks_list_calendars: no parameters; lists own and shared VTODO-capable calendars.
- mcp__NextCloud__tasks_list_tasks: requires calendar (VTODO calendar path from List task calendars); optional include_completed (boolean, default false), category (exact match ignoring case, not a pattern), parent (task UID to list direct subtasks), limit (integer 1-200, default 50), offset (integer 0-1000000, default 0; use nextOffset to continue).
- mcp__NextCloud__mail_list_accounts: no parameters; lists the user's own configured Nextcloud Mail accounts (id, name, e-mail address); excludes accounts delegated by other people; read-only, does not contact the mail server.
- All five schemas set additionalProperties: false.

## Concepts
- Nextcloud MCP tools
- calendar_list_events
- tasks_list_tasks
- VTODO tasks
- tool schema discovery
- pagination offset/limit

_Importance: 3 · Confidence: 1_
