---
type: Search
title: Tool search for calendar and reminder tools
description: Found Google Calendar events tool and Slack reminders tool
resource: agentmemory://observation/obs_my1ovco9_a82db4f6dc60
tags: ["tool search", "Google Calendar API", "Slack reminders", "search"]
timestamp: 2026-12-24T15:00:49.257856+00:00
source: agentmemory
session_id: local-c2280fe6f1e5706042515895a2b548aadcf6108ee8a329a0a42a5ea3e61c95a4
importance: 3
confidence: 1
---
# Summary

A tool search was performed to locate calendar and reminder listing tools. The Google Calendar connector's EVENTS_LIST_ALL_CALENDARS tool was found as a strong match for listing events across calendars within a time range, and the Slack connector's LIST_REMINDERS tool was found for listing reminders.

## Facts
- Searched queries: "calendar list events today" and "reminders list due"
- Strong match for calendar: connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS (requires time_min, time_max)
- Strong match for reminders: connectors__slack__LIST_REMINDERS
- 3167 total tools available in registry

## Concepts
- tool search
- Google Calendar API
- Slack reminders

_Importance: 3 · Confidence: 1_
