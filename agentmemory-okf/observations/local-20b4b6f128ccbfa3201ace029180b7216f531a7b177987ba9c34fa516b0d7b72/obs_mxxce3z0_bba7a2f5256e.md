---
type: discovery
title: tool_describe exposed three tool interfaces
description: Described mcp__iMCP__events_fetch, mcp__iMCP__location_current, and pa plugin
resource: agentmemory://observation/obs_mxxce3z0_bba7a2f5256e
tags: ["tool discovery / tool_describe", "MCP calendar events API", "Personal Assistant plugin", "discovery"]
timestamp: 2026-12-21T14:00:24.732842+00:00
source: agentmemory
session_id: local-20b4b6f128ccbfa3201ace029180b7216f531a7b177987ba9c34fa516b0d7b72
importance: 5
confidence: 1
---
# Summary

A tool_describe call inspected three tool interfaces: a calendar events fetcher, a current-location provider, and the Personal Assistant plugin. The pa plugin exposes a broad operation set for actions, authorizations, events, projections, and trips, with explicit guidance to record evidence and avoid inferring approvals from credentials. This discovery establishes the available tool contracts for subsequent agent use.

## Facts
- tool_describe returned ok in 39ms; task_id cron:a9b330e497a5:bbae22f4e2a140f19def2ee6d09a9e67
- mcp__iMCP__events_fetch fetches calendar events with filters: availability, calendars, start, end, query, status, hasAlarms, includeAllDay, isRecurring
- mcp__iMCP__location_current returns the user's current location with no parameters
- pa (Personal Assistant Plugin) supports operations: status, capabilities, context, recipes, action_*, authorization_*, event_upsert, projection_*, reconcile, freshness, disconnect, automations, setup, trip_*, browser_session, profile, evidence
- pa plugin guidance: record real owner tasks and time records; never infer authentication, spending, or messaging approval from configuration or credential access

## Concepts
- tool discovery / tool_describe
- MCP calendar events API
- Personal Assistant plugin

_Importance: 5 · Confidence: 1_
