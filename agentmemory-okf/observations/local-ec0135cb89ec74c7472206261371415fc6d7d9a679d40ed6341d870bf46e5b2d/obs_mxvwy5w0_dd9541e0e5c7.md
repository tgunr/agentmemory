---
type: discovery
title: Described three MCP tools: events_fetch, location_current, pa
description: tool_describe returned JSON schemas for calendar events, current location, and personal assistant plugin
resource: agentmemory://observation/obs_mxvwy5w0_dd9541e0e5c7
tags: ["calendar events API", "location service", "personal assistant plugin", "evidence tracking", "trip planning", "discovery"]
timestamp: 2026-12-20T14:00:20.302342+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 4
confidence: 1
---
# Summary

A tool_describe call inspected three MCP tool names and returned their schemas. The events_fetch tool supports flexible calendar event filtering, location_current provides current location with no inputs, and pa is a personal assistant plugin covering evidence tracking, trip planning, action and authorization lifecycle, and profile management. The pa output was truncated.

## Facts
- mcp__iMCP__events_fetch: fetches calendar events with filters availability (busy/free/tentative/unavailable), status (none/tentative/confirmed/canceled), calendars array (empty = all), start/end date-time, query text, hasAlarms, includeAllDay (default true), isRecurring
- mcp__iMCP__location_current: returns the user's current location with no required parameters
- pa: Personal Assistant Plugin operations include status, capabilities, context, recipes, evidence, action_upsert/prepare/confirm/cancel/claim/result, authorization_prepare/confirm/cancel/status, event_upsert, projection_claim/result, reconcile, freshness, disconnect, automations, next_action, setup, trip_import/trip_watch_plan/trip_offer, browser_session, profile
- pa evidence operations record/update/list owner tasks with area, due, agreed outcome, result, owner acceptance, and fact sources, plus baseline and day30 time records
- The pa parameter description output was truncated after "moment" enum values

## Concepts
- calendar events API
- location service
- personal assistant plugin
- evidence tracking
- trip planning

_Importance: 4 · Confidence: 1_
