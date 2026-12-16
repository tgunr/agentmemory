---
type: discovery
title: Extract recent user prompts from Hermes state database
description: Querying SQLite database for historical session context
resource: agentmemory://observation/obs_muuvpupx_f51ebc234daa
tags: ["SQLite database querying", "session history analysis", "context compaction", "Hermes memory graph", "discovery"]
timestamp: 2026-10-05T06:38:59.778383+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

The agent executed a Python script to query the local Hermes SQLite database for recent user interactions. This was done to understand the user's recent concerns, specifically around environment configuration (Python paths, shell usage) and Hermes-specific features.

## Facts
- Queried ~/.hermes/state.db for messages from the last 21 days.
- Filtered for 'user' roles from 'desktop' and 'tui' sources.
- Extracted 60 recent high-length user prompts.
- Saved extracted data to /tmp/hermes_prompts.json.
- User themes include Python interpreter management, Hermes memory graph, and model provider comparisons (kilo/auto-free vs MOA/Free).

## Concepts
- SQLite database querying
- session history analysis
- context compaction
- Hermes memory graph

## Files
- `~/.hermes/state.db`
- `/tmp/hermes_prompts.json`

_Importance: 5 · Confidence: 1_
