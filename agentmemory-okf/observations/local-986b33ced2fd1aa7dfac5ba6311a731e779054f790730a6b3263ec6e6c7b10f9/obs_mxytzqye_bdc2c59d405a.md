---
type: discovery
title: Described pa, googlecalendar EVENTS_LIST, and session_search tools
description: tool_describe returned parameter schemas for three tools
resource: agentmemory://observation/obs_mxytzqye_bdc2c59d405a
tags: ["Personal Assistant Plugin", "tool discovery", "assistant operations schema", "discovery"]
timestamp: 2026-12-22T15:00:53.942467+00:00
source: agentmemory
session_id: local-986b33ced2fd1aa7dfac5ba6311a731e779054f790730a6b3263ec6e6c7b10f9
importance: 3
confidence: 1
---
# Summary

Discovered the available tool schemas needed to interact with the Personal Assistant Plugin, Google Calendar events listing, and session search. The pa tool exposes a broad operation set spanning trip planning, actions, authorizations, projections, and evidence tracking, which can be reused without repeating setup.

## Facts
- tool_describe called with names ["pa", "connectors__googlecalendar__EVENTS_LIST", "session_search"]
- The "pa" tool is a Personal Assistant Plugin supporting operations: status, capabilities, context, recipes, trip_import, export, action_upsert/prepare/confirm/cancel/claim/result, authorization_prepare/confirm/cancel/status, event_upsert, projection_claim/result, reconcile, freshness, disconnect, automations, next_action, setup, trip_watch_plan, trip_offer, browser_session, profile, evidence
- pa evidence operation records/updates/lists real owner tasks (area, due, agreed outcome, result, owner acceptance, fact sources) and baseline/day30 time records; exports for scorecard
- Output was truncated; full schemas for connectors__googlecalendar__EVENTS_LIST and session_search not shown beyond pa parameters

## Concepts
- Personal Assistant Plugin
- tool discovery
- assistant operations schema

_Importance: 3 · Confidence: 1_
