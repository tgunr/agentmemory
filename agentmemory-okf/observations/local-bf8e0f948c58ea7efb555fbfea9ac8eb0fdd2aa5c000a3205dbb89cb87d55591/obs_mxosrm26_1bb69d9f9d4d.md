---
type: discovery
title: Inspect Warp OSS local configuration and SQLite schema
description: Exploring ~/.warp-oss/ and the application's SQLite database
resource: agentmemory://observation/obs_mxosrm26_1bb69d9f9d4d
tags: ["SQLite schema", "Diesel migrations", "Local application storage", "discovery"]
timestamp: 2026-12-15T14:28:52.974815+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The agent inspected the local Warp OSS directory and queried the SQLite database to understand the application's data model and schema migration state. This provides visibility into how agent tasks, conversations, and memory are persisted.

## Facts
- Configuration is stored in ~/.warp-oss/settings.toml
- User database is located at ~/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.warp.WarpOss/warp.sqlite
- Database uses Diesel for migrations, with the latest version being 20260826024114
- Key tables include agent_conversations, agent_tasks, ai_memory_panes, and projects
- No tables matching '%welcome%' were found in sqlite_master

## Concepts
- SQLite schema
- Diesel migrations
- Local application storage

## Files
- `~/.warp-oss/settings.toml`
- `~/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.warp.WarpOss/warp.sqlite`

_Importance: 5 · Confidence: 1_
