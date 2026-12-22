---
type: Search
title: Tool search found calendar event and Slack reminder APIs
description: Tool search for calendar events and task reminders returned candidate tools
resource: agentmemory://observation/obs_mxxekgse_f30490d0cadb
tags: ["tool_search", "Google Calendar events list", "Slack reminders", "calendar event listing", "reminder CRUD", "MCP Cloudflare risk event clusters", "search"]
timestamp: 2026-12-21T15:01:20.510269+00:00
source: agentmemory
session_id: local-02567c0c3f93bbc5591dd1371d1ead89c01d975b814f8837ad147e879b4953b3
importance: 3
confidence: 1
---
# Summary

A tool search for calendar events and task reminders surfaced a large catalog of available tools with strong matches in Google Calendar and Slack reminder operations. The results indicate the next step should use the Google Calendar events list tool and Slack reminder list/retrieve tools rather than the partial kanban reminder search. The truncated output limits full inspection of unrelated Cloudflare tools.

## Facts
- tool_search queries were "calendar list events" and "task list reminders".
- The search reported total_available: 3286 tools.
- For calendar list events, strong matches included connectors__googlecalendar__EVENTS_LIST and mcp__cloudflare__zeroTrust_riskScoring_eventClusters_list; several Cloudflare list tools were partial and missing "events".
- connectors__googlecalendar__EVENTS_LIST lists or incrementally synchronizes events from one calendar, defaulting to the connected user's primary calendar, and supports timeMin/timeMax, singleEvents, showDeleted, query, orderBy, pageToken, and syncToken; a sync token cannot be combined with event, text, property, time, update-time, or ordering filters.
- For task list reminders, strong matches included connectors__slack__LIST_REMINDERS, connectors__slack__CREATE_A_REMINDER, connectors__slack__GET_REMINDER, and connectors__slack__DELETE_REMINDER; reminders_kanban_ask was partial and missing "list".
- The tool output was truncated after part of a Cloudflare billing tool description, but the relevant match metadata was returned.

## Concepts
- tool_search
- Google Calendar events list
- Slack reminders
- calendar event listing
- reminder CRUD
- MCP Cloudflare risk event clusters

_Importance: 3 · Confidence: 1_
