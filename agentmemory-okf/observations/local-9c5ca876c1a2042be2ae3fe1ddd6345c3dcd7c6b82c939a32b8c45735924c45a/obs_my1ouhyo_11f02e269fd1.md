---
type: discovery
title: Described iMCP calendar and reminders fetch tools
description: Retrieved parameter schemas for events_fetch and reminders_fetch
resource: agentmemory://observation/obs_my1ouhyo_11f02e269fd1
tags: ["MCP tools", "calendar events", "reminders", "iMCP", "discovery"]
timestamp: 2026-12-24T15:00:09.456606+00:00
source: agentmemory
session_id: local-9c5ca876c1a2042be2ae3fe1ddd6345c3dcd7c6b82c939a32b8c45735924c45a
importance: 2
confidence: 1
---
# Summary

Tool describe call returned full parameter schemas for two iMCP tools. events_fetch supports calendar filtering, date ranges, availability/status enums, recurring flag, and text query. reminders_fetch supports completion filter, list filter, date range, and text query. No errors occurred.

## Facts
- events_fetch: Get events from calendar with filtering by availability, calendars, date range, alarms, recurring status, query, status
- reminders_fetch: Get reminders with filtering by completed status, lists, date range, query
- Both tools accept optional start/end date-time and default to local time when timezone omitted

## Concepts
- MCP tools
- calendar events
- reminders
- iMCP

_Importance: 2 · Confidence: 1_
