---
type: FileRead
title: Read kilo_usage.py script
description: Examining the Kilo usage meter data collector
resource: agentmemory://observation/obs_mtydn372_6ebb5dcc5060
tags: ["trPC API", "MCP server", "SQLite session tracking", "token usage monitoring", "Python automation", "fileread"]
timestamp: 2026-09-12T12:44:20.075354+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

The script acts as a bridge between the Hermes environment and a UI (BetterTouchTool) to display usage metrics. It implements two different logic paths depending on whether the current model is a "free" model or a paid Kilo model.

## Facts
- The script monitors Hermes model/provider usage.
- Paid models: Fetches credit/pass balance via Kilo trpc API (app.kilo.ai).
- Free models: Pulls token input/output counts from a local SQLite database (state.db).
- Outputs data to BetterTouchTool via a BTT MCP server (http://127.0.0.1:64832/mcp).
- Uses tRPC batching to fetch user credits and subscription state.

## Concepts
- trPC API
- MCP server
- SQLite session tracking
- token usage monitoring
- Python automation

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 4 · Confidence: 1_
