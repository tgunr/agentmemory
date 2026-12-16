---
type: CommandRun
title: List recent Himalaya envelopes
description: Querying Himalaya CLI for envelope timestamps
resource: agentmemory://observation/obs_mtw0jwee_774ae66534e5
tags: ["CLI automation", "JSON parsing", "Himalaya envelopes", "commandrun"]
timestamp: 2026-09-10T21:02:23.938811+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_160025
importance: 2
confidence: 1
---
# Summary

The user executed a piped command to extract and sort the most recent envelope dates from the Himalaya CLI. This helps establish a timeline of recent activity or envelope creation.

## Facts
- Command used: himalaya -o json envelope list --account default
- Retrieved the three most recent envelope timestamps for 2026-09-10
- Timestamps found: 17:36+00:00, 16:21+00:00, 15:39+00:00

## Concepts
- CLI automation
- JSON parsing
- Himalaya envelopes

_Importance: 2 · Confidence: 1_
