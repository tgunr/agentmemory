---
type: discovery
title: Inspect MCP tool schemas for events, location, personal assistant, reminders
description: Cron task invoked tool_describe on four iMCP tools; schema output truncated but confirms available interfaces
resource: agentmemory://observation/obs_my1mpjb9_8869ffa072c0
tags: ["MCP tool schema discovery", "calendar events filtering", "personal assistant plugin", "reminders", "cron scheduled task", "discovery"]
timestamp: 2026-12-24T14:00:18.693707+00:00
source: agentmemory
session_id: local-65e33402b547ed4e890825c4a6e322a2e0b5bfddc466719a83f65bc3cff3d957
importance: 4
confidence: 1
---
# Summary

A cron-driven task used tool_describe to inspect the schemas of calendar, location, personal assistant, and reminder tools before making calls. The discovery confirms the available integrations and their parameter shapes, though the output was truncated partway through the personal assistant schema.

## Facts
- tool_describe was called with names: mcp__iMCP__events_fetch, mcp__iMCP__location_current, pa, mcp__iMCP__reminders_fetch.
- mcp__iMCP__events_fetch supports filtering by calendar names, start/end date-times, availability (busy/free/tentative/unavailable), status (none/tentative/confirmed/canceled), query text, isRecurring, hasAlarms, and includeAllDay.
- mcp__iMCP__location_current takes no parameters and returns the user's current location.
- pa is a Personal Assistant Plugin exposing operations including status, capabilities, context, recipes, trip_import, export, action_upsert/action_prepare/action_confirm/action_cancel/action_claim/action_result, authorization flows, event_upsert, projection_claim/result, reconcile, freshness, disconnect, automations, next_action, setup, trip_watch_plan, trip_offer, browser_session, profile, and evidence.
- The pa description notes it manages eight recipes and warns never to infer authentication, spending, or messaging approval from configuration or credential access.
- The pa schema payload was truncated in the output, so full parameter details for reminders and remaining fields are not captured.
- Execution returned status ok with no error in 44 ms; task id cron:a9b330e497a5:01d4636e30f749d3ac11239ead670255.

## Concepts
- MCP tool schema discovery
- calendar events filtering
- personal assistant plugin
- reminders
- cron scheduled task

_Importance: 4 · Confidence: 1_
