---
type: discovery
title: Tool schema discovery for pa, Google Calendar, and memory tools
description: cron task tool_describe call returned schemas for three tools
resource: agentmemory://observation/obs_mxxekkyl_908db004b835
tags: ["Personal Assistant Plugin", "tool schema discovery", "Google Calendar events", "agent memory", "trip watch plan", "HB2 quiet hours", "authorization flow", "evidence scorecard", "discovery"]
timestamp: 2026-12-21T15:01:25.917826+00:00
source: agentmemory
session_id: local-02567c0c3f93bbc5591dd1371d1ead89c01d975b814f8837ad147e879b4953b3
importance: 2
confidence: 1
---
# Summary

A cron task invoked tool_describe to inspect available tool schemas before proceeding. The output described the Personal Assistant Plugin with extensive trip, action, authorization, and evidence operations, plus Google Calendar event listing and agent memory tools. This schema context informs subsequent tool selection and parameter usage.

## Facts
- tool_describe returned tool schemas for pa (Personal Assistant Plugin), connectors__googlecalendar__EVENTS_LIST, and mcp__agentmemory__memory_frontier
- pa exposes operations including status, capabilities, context, recipes, trip_import, export, action_upsert/prepare/confirm/cancel/claim/result, authorization_prepare/confirm/cancel/status, event_upsert, projection_claim/result, reconcile, freshness, disconnect, automations, next_action, setup, trip_watch_plan, trip_offer, browser_session, profile, and evidence
- pa data schema fields include action, bb_session_id, region, trip_id, departure_at, arrival_at, arrival_timezone, commitments, airport_lead_minutes, airport_transfer_minutes, weather_included_minutes, check_in_lead_minutes, hb2_quiet_hours (default 22:00-08:00), armed, hb2_timezone, reserve, moment (check_in_window/arrival_logistics/watch), arm, check_in_window_hours (1-72), night_alerts, weather, reason (declined/not_allowlisted/max_active/held_past_leave_by/unsupported_chat), expires_at, wakes, and segments
- pa guidance states never infer authentication, spending, or messaging approval from configuration or credential access; evidence recording requires real owner task details (area, due, agreed outcome, result, owner acceptance, fact sources) plus baseline and day30 time records for scorecard export

## Concepts
- Personal Assistant Plugin
- tool schema discovery
- Google Calendar events
- agent memory
- trip watch plan
- HB2 quiet hours
- authorization flow
- evidence scorecard

_Importance: 2 · Confidence: 1_
