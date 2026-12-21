---
type: discovery
title: NextCloud MCP tool schemas discovered (calendar, tasks, mail)
description: Tool descriptions and parameter schemas for five NextCloud MCP read-only tools
resource: agentmemory://observation/obs_mw51kzyq_c31eaefafa4f
tags: ["NextCloud MCP", "calendar events listing", "VTODO tasks", "mail accounts", "tool schema discovery", "read-only API", "ISO date range filtering", "pagination offset/limit", "discovery"]
timestamp: 2026-11-06T14:00:35.089159+00:00
source: agentmemory
session_id: local-95ddbdded5e61bd4eee57341ad6115106f5d8158af041a4de3aa18a3a098acbd
importance: 4
confidence: 1
---
# Summary

The agent inspected the schemas of five NextCloud MCP tools covering calendars, tasks, and mail accounts. This establishes the exact parameter names and defaults (e.g., the 7-day default event window and the required calendar path for task listing) needed to make valid calls. All five are read-only listing operations.

## Facts
- mcp__NextCloud__calendar_list_calendars: no parameters; lists calendars visible to the user.
- mcp__NextCloud__calendar_list_events: optional params calendar (string, 1-1024), from (ISO date, 10-40 chars), to (ISO date, 10-40 chars); default range is next 7 days; nothing required.
- mcp__NextCloud__tasks_list_calendars: no parameters; lists own and shared calendars supporting tasks (VTODO).
- mcp__NextCloud__tasks_list_tasks: required calendar (VTODO calendar path); optional include_completed (bool, default false), category (exact, case-insensitive, not a pattern), parent (task UID for direct subtasks), limit (int 1-200, default 50), offset (int 0-1000000, default 0; use nextOffset to continue).
- mcp__NextCloud__mail_list_accounts: no parameters; lists accounts configured in Nextcloud Mail with id, name and e-mail address; excludes accounts delegated by other people; read-only, does not contact the mail server.

## Concepts
- NextCloud MCP
- calendar events listing
- VTODO tasks
- mail accounts
- tool schema discovery
- read-only API
- ISO date range filtering
- pagination offset/limit

_Importance: 4 · Confidence: 1_
