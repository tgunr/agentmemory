---
type: CommandRun
title: List Himalaya envelopes
description: Checking for recent email envelopes via CLI
resource: agentmemory://observation/obs_mtyr3tg7_6aa39b0941c1
tags: ["email client", "himalaya CLI", "envelope management", "commandrun"]
timestamp: 2026-09-12T19:01:15.599962+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_140005
importance: 2
confidence: 0.9
---
# Summary

The user attempted to list recent email envelopes using the Himalaya CLI. No envelopes were found matching the criteria for dates after 2026-09-12.

## Facts
- Command executed: himalaya envelope list --account default -s 50 "after 2026-09-12"
- The command returned an empty list of envelopes for the specified timeframe

## Concepts
- email client
- himalaya CLI
- envelope management

_Importance: 2 · Confidence: 0.9_
