---
type: CommandRun
title: Search for /usr/bin/calendar references
description: grep search in .hermes directory
resource: agentmemory://observation/obs_mto6606j_237dcae56e2c
tags: ["cron task failure", "calendar lookup error", "binary file grep", "commandrun"]
timestamp: 2026-09-05T09:17:23.943531+00:00
source: agentmemory
session_id: 20260905_041404_21d523
importance: 5
confidence: 1
---
# Summary

The search confirms that the system is incorrectly attempting to use /usr/bin/calendar for calendar lookups. This was identified as a failure point in a previous user interaction recorded in the interrupted turns and logs.

## Facts
- /usr/bin/calendar is identified as a source of failure in a cron task.
- A user prompt in interrupted_turns.json notes that /usr/bin/calendar is not a personal calendar reader.
- The error is documented in /Users/davec/.hermes/logs/agent.log at line 32020.
- Matches found in binary state.db and state.db-wal.

## Concepts
- cron task failure
- calendar lookup error
- binary file grep

## Files
- `/Users/davec/.hermes/desktop/interrupted_turns.json`
- `/Users/davec/.hermes/logs/agent.log`
- `/Users/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
