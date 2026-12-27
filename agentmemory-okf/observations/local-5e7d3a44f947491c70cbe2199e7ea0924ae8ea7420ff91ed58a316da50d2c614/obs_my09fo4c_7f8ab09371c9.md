---
type: discovery
title: Tool schemas for Personal Assistant, Google Calendar, and agentmemory
description: tool_describe returned available tool definitions; output was truncated after part of the PA schema
resource: agentmemory://observation/obs_my09fo4c_7f8ab09371c9
tags: ["Personal Assistant Plugin", "tool schema discovery", "Google Calendar events", "agentmemory", "MCP tools", "replay-safe state-loop receipts", "trip watch planning", "discovery"]
timestamp: 2026-12-23T15:00:57.180363+00:00
source: agentmemory
session_id: local-5e7d3a44f947491c70cbe2199e7ea0924ae8ea7420ff91ed58a316da50d2c614
importance: 5
confidence: 1
---
# Summary

A tool discovery call returned definitions for a Personal Assistant plugin, Google Calendar event listing, and two agentmemory tools. This matters because it clarifies available operations and constraints, but the truncated output limits full schema knowledge for the non-PA tools.

## Facts
- tool_describe returned definitions for pa, connectors__googlecalendar__EVENTS_LIST, mcp__agentmemory__memory_frontier, and mcp__agentmemory__memory_sessions.
- pa is a Personal Assistant Plugin for recovering focused context, managing eight recipes, preserving provider evidence, and maintaining replay-safe state-loop receipts; it warns not to infer authentication, spending, or messaging approval from configuration or credential access.
- pa capabilities and recipes are for setup/missing integrations and locating a needed qualified skill; load personal-assistant:personal-assistant for setup and operation contracts.
- pa operations include status, capabilities, context, recipes, trip_import, export, action_upsert/action_prepare/action_confirm/action_cancel/action_claim/action_result, authorization_prepare/authorization_confirm/authorization_cancel/authorization_status, event_upsert, projection_claim/projection_result, reconcile, freshness, disconnect, automations, next_action, setup, trip_watch_plan, trip_offer, browser_session, profile, and evidence.
- pa data parameters include action, bb_session_id, region, trip_id, departure_at, arrival_at, arrival_timezone, commitments, airport_lead_minutes, airport_transfer_minutes with max 600, weather_included_minutes, check_in_lead_minutes, hb2_quiet_hours with default 22:00-08:00, armed, hb2_timezone, reserve with default true, moment with check_in_window/arrival_logistics/watch, arm with the same moments, check_in_window_hours with range 1-72, night_alerts, weather, reason with declined/not_allowlisted/max_active/held_past_leave_by/unsupported_chat, expires_at, wakes, and segments.
- The tool output was truncated, so schemas for Google Calendar EVENTS_LIST and agentmemory memory_frontier/memory_sessions were not fully visible.
- The call completed with status ok and no error after 585 ms.

## Concepts
- Personal Assistant Plugin
- tool schema discovery
- Google Calendar events
- agentmemory
- MCP tools
- replay-safe state-loop receipts
- trip watch planning

_Importance: 5 · Confidence: 1_
