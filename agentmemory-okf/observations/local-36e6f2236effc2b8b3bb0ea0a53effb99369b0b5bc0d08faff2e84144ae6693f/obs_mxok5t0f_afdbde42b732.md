---
type: Search
title: Search for quiet_hours implementation
description: Searching for usage of 'quiet_hours' pattern in personal-assistant plugin
resource: agentmemory://observation/obs_mxok5t0f_afdbde42b732
tags: ["configuration schema", "regex validation", "quiet_hours", "hb2_quiet_hours", "search"]
timestamp: 2026-12-15T10:27:58.623906+00:00
source: agentmemory
session_id: local-36e6f2236effc2b8b3bb0ea0a53effb99369b0b5bc0d08faff2e84144ae6693f
importance: 4
confidence: 1
---
# Summary

The search identified how 'quiet_hours' and 'hb2_quiet_hours' are defined, validated, and used for logic in the personal-assistant plugin. This provides a map of the configuration schema and the trip observation logic related to quiet periods.

## Facts
- The pattern 'quiet_hours' (and 'hb2_quiet_hours') is used across multiple files: entry.py, observe.py, trip_watch.py, and automation_workflow.py.
- hb2_quiet_hours follows a 'HH:MM-HH:MM' format with a default of '22:00-08:00'.
- trip_watch.py contains validation logic, regex matching, and error handling for quiet hours.
- Automation workflow handles 'quiet_hours' changes and validates time formats.

## Concepts
- configuration schema
- regex validation
- quiet_hours
- hb2_quiet_hours

## Files
- `/Users/davec/.hermes/profiles/free/plugins/personal-assistant/personal_assistant/entry.py`
- `/Users/davec/.hermes/profiles/free/plugins/personal-assistant/personal_assistant/observe.py`
- `/Users/davec/.hermes/profiles/free/plugins/personal-assistant/personal_assistant/trip_watch.py`
- `/Users/davec/.hermes/profiles/free/plugins/personal-assistant/personal_assistant/automation_workflow.py`

_Importance: 4 · Confidence: 1_
