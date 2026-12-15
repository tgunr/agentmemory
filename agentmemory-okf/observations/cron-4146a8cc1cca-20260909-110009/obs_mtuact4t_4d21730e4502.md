---
type: CommandRun
title: List Himalaya envelope timestamps
description: Querying Himalaya CLI for available envelope dates
resource: agentmemory://observation/obs_mtuact4t_4d21730e4502
tags: ["Himalaya CLI", "envelope management", "timestamp extraction", "commandrun"]
timestamp: 2026-09-09T16:01:16.917655+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_110009
importance: 3
confidence: 1
---
# Summary

The user executed a shell pipeline to retrieve a unique list of available envelope timestamps from the Himalaya account. This provides a timeline of available data snapshots or envelope states.

## Facts
- Command used: himalaya envelope list --account default
- Output contains several unique timestamps from 2026-09-09 between 13:56 and 15:20 UTC
- The command filtered out warnings and extracted the 6th column of the pipe-delimited output

## Concepts
- Himalaya CLI
- envelope management
- timestamp extraction

_Importance: 3 · Confidence: 1_
