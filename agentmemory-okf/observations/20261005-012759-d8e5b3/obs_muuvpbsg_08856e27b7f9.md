---
type: CommandRun
title: Analyze usage and billing via SQLite
description: Querying ~/.hermes/state.db for model and session statistics
resource: agentmemory://observation/obs_muuvpbsg_08856e27b7f9
tags: ["SQL analytics", "usage monitoring", "SQLite", "billing analysis", "commandrun"]
timestamp: 2026-10-05T06:38:35.246246+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

Executed multiple SQL queries against the local Hermes state database to summarize model usage, session sources, and high-cost sessions over the last 30 days. This provides visibility into resource consumption and billing distribution across different interaction modes.

## Facts
- Top model by calls: kilo-auto/efficient (4885 calls)
- Primary sources: cron (546 sessions) and desktop (125 sessions)
- Top cost sources: desktop, kanban, and tui exhibit significant negative estimated cost values in the database
- Most frequent models include kilo-auto variants and stepfun/step-3.7-flash

## Concepts
- SQL analytics
- usage monitoring
- SQLite
- billing analysis

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
