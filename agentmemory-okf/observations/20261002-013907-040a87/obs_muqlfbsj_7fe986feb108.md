---
type: discovery
title: Inspect Hermes state database schema and session
description: Analyzing SQLite schema and local storage paths
resource: agentmemory://observation/obs_muqlfbsj_7fe986feb108
tags: ["SQLite schema inspection", "session management", "metadata tracking", "local storage layout", "discovery"]
timestamp: 2026-10-02T06:39:47.810446+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 5
confidence: 1
---
# Summary

The agent queried the internal SQLite database to understand the session management schema. This provides visibility into how Hermes tracks usage, billing, git integration, and session state.

## Facts
- The Hermes state database is located at /Users/davec/.hermes/state.db
- The 'sessions' table contains extensive metadata including billing, git, compression, and handoff status
- Current session ID is '20261002_013907_040a87' with source 'desktop' and profile 'default'
- Local directories /Users/davec/.hermes and ~/Library/Application Support/Hermes both exist

## Concepts
- SQLite schema inspection
- session management
- metadata tracking
- local storage layout

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
