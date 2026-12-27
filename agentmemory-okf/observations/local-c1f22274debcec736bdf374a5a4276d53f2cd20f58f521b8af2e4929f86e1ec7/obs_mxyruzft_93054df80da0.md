---
type: discovery
title: Personal Assistant (pa) plugin tool schema retrieved
description: tool_describe call for the pa plugin exposing operations, parameters and safety rules
resource: agentmemory://observation/obs_mxyruzft_93054df80da0
tags: ["Personal Assistant Plugin", "tool_describe schema discovery", "evidence ledger and scorecard export", "replay-safe state-loop receipts", "trip watch and check-in scheduling", "HB2 quiet hours", "discovery"]
timestamp: 2026-12-22T14:01:12.425688+00:00
source: agentmemory
session_id: local-c1f22274debcec736bdf374a5a4276d53f2cd20f58f521b8af2e4929f86e1ec7
importance: 5
confidence: 1
---
# Summary

The agent invoked tool_describe to learn the pa Personal Assistant plugin's capabilities before relying on it. The result defines the operation surface, data schema and safety constraints that future calls must respect; the truncated output means only partial schema details were captured.

## Facts
- tool_describe with names ["pa"] returned the description and JSON schema for the Personal Assistant Plugin, which recovers focused context, manages eight recipes, and preserves provider evidence and replay-safe state-loop receipts.
- Guidance: use capabilities for setup or a missing integration and recipes to locate a needed qualified skill; load personal-assistant:personal-assistant for setup and operation contracts; reuse known context without repeating setup.
- Hard constraint: never infer authentication, spending or messaging approval from configuration or credential access.
- evidence operation records, updates and lists real owner tasks with area, due, agreed outcome, result, owner acceptance and fact sources, plus baseline and day30 time records; export feeds the scorecard.
- Operation enum includes status, capabilities, context, recipes, trip_import, export, action_upsert/prepare/confirm/cancel/claim/result, authorization_prepare/confirm/cancel/status, event_upsert, projection_claim/result, reconcile, freshness, disconnect, automations, next_action, setup, trip_watch_plan, trip_offer, browser_session, profile and evidence.
- Data schema covers trip planning (trip_id, departure_at, arrival_at, arrival_timezone, commitments, airport_lead_minutes, airport_transfer_minutes max 600, check_in_lead_minutes, weather_included_minutes, check_in_window_hours 1-72), HB2 quiet hours default 22:00-08:00 with hb2_timezone and armed state including confirmation-pending wakes, moments check_in_window/arrival_logistics/watch, reason enum declined/not_allowlisted/max_active/held_past_leave_by/unsupported_chat, plus expires_at and wakes.
- The returned schema payload was truncated mid-definition ("[...truncated]"), so full details of later parameters were not available.

## Concepts
- Personal Assistant Plugin
- tool_describe schema discovery
- evidence ledger and scorecard export
- replay-safe state-loop receipts
- trip watch and check-in scheduling
- HB2 quiet hours

_Importance: 5 · Confidence: 1_
