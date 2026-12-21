---
type: discovery
title: Tool schema discovery for iMCP Apple integrations and Apple Mail
description: Cron task described 5 MCP tools for calendar, location, reminders, and mail access
resource: agentmemory://observation/obs_mxj20cfm_a927734ddc2b
tags: ["MCP tool discovery", "tool_describe", "iMCP Apple integration", "calendar event querying", "reminders filtering", "Apple Mail operations", "current location lookup", "cron scheduled task", "discovery"]
timestamp: 2026-12-11T14:00:59.890421+00:00
source: agentmemory
session_id: local-d133cf5420c159cb6c072ad6330a02f54fd44e723c53c6df15d6a3a58c42d56d
importance: 4
confidence: 1
---
# Summary

A scheduled cron task called tool_describe to learn the parameter schemas for five MCP tools covering Apple event kit data (events_fetch, calendars_list, reminders_fetch), device location (location_current), and Apple Mail (mail). All tools have no required parameters, so they can be called with empty objects for default behavior. This discovery establishes the available capabilities for a personal-assistant style workflow combining schedule, location, and email context.

## Facts
- tool_describe succeeded in 217ms with status ok, no error, invoked by cron task a9b330e497a5:2e7529aa48d040d9bcee57afb46ed9b9
- mcp__iMCP__events_fetch: fetches calendar events; optional params availability (busy/free/tentative/unavailable), calendars (string array, empty = all), start and end (date-time; start defaults to now, end defaults to one week from start or one day if start is date-only; local time assumed when timezone omitted), hasAlarms (boolean), includeAllDay (boolean, default true), isRecurring (boolean), query (matches event titles and locations), status (none/tentative/confirmed/canceled); required: none
- mcp__iMCP__calendars_list: lists available calendars; no parameters required
- mcp__iMCP__location_current: returns the user's current location; no parameters required
- mcp__iMCP__reminders_fetch: fetches reminders; optional params completed (true = completed, false = incomplete, omitted = all), lists (empty = all), start/end date-time range (date-only = local midnight), query (matches reminder titles); required: none
- mcp__apple_mcp__mail: interacts with Apple Mail; operation enum is unread | search | send | mailboxes | accounts; optional account (searches all accounts if omitted), optional mailbox (defaults to inbox or all mailboxes); schema output was truncated

## Concepts
- MCP tool discovery
- tool_describe
- iMCP Apple integration
- calendar event querying
- reminders filtering
- Apple Mail operations
- current location lookup
- cron scheduled task

_Importance: 4 · Confidence: 1_
