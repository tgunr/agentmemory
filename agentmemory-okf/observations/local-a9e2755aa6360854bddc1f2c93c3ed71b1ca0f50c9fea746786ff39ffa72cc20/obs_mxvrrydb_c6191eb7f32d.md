---
type: CommandRun
title: pa tool schema described via tool_describe
description: Described Personal Assistant Plugin (pa) and pa_call tools
resource: agentmemory://observation/obs_mxvrrydb_c6191eb7f32d
tags: ["Personal Assistant Plugin", "pa tool", "replay-safe state-loop receipts", "evidence tracking", "trip and logistics operations", "commandrun"]
timestamp: 2026-12-20T11:35:32.540786+00:00
source: agentmemory
session_id: local-a9e2755aa6360854bddc1f2c93c3ed71b1ca0f50c9fea746786ff39ffa72cc20
importance: 4
confidence: 1
---
# Summary

A tool_describe call was made to inspect the pa and pa_call tool schemas. The pa tool is a Personal Assistant Plugin that handles context recovery, recipe management, trip/logistics operations, action and authorization workflows, and evidence tracking for scorecard export. The full schema output was truncated, so not all parameter details were captured.

## Facts
- Tool names requested: pa, pa_call
- pa tool description: Personal Assistant Plugin for recovering focused context, managing eight recipes, preserving provider evidence and replay-safe state-loop receipts
- pa operations include: status, capabilities, context, recipes, setup, trip_import, export, action_*, authorization_*, event_upsert, projection_*, reconcile, freshness, disconnect, automations, next_action, browser_session, profile, evidence
- pa data parameters support trips, segments, airport logistics, check-in windows, HB2 quiet hours, wakes, commitments, and evidence recording
- Output was truncated after segments parameter definition

## Concepts
- Personal Assistant Plugin
- pa tool
- replay-safe state-loop receipts
- evidence tracking
- trip and logistics operations

## Files
- `tool_describe`

_Importance: 4 · Confidence: 1_
