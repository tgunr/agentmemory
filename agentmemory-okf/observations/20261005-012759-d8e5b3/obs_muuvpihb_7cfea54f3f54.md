---
type: discovery
title: System Usage and Session Analytics Query
description: Analyzing model performance, costs, and session efficiency from state.db
resource: agentmemory://observation/obs_muuvpihb_7cfea54f3f54
tags: ["SQL analytics", "token usage", "session management", "cost estimation", "compression efficiency", "discovery"]
timestamp: 2026-10-05T06:38:43.916911+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

The agent executed a series of SQL queries against the local Hermes state database to audit system usage over the last 30 days. This provides visibility into model popularity, cost drivers, and potential issues with session compression/rewind mechanisms.

## Facts
- Top task/model combo is kilo-auto/efficient with high call count and significant token usage.
- Most long-running interactive sessions use kilo-auto/efficient or kilo-auto/free.
- Metrics include task type, model name, session counts, token counts (in/out), and estimated USD cost.
- Session efficiency metrics include rewind counts, compression effectiveness, and compression overload streaks.

## Concepts
- SQL analytics
- token usage
- session management
- cost estimation
- compression efficiency

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
