---
type: CommandRun
title: Inspect Diesel database migrations
description: Checking synchronization between SQLite schema migrations and disk files
resource: agentmemory://observation/obs_mxosrvgx_242e6576d720
tags: ["Diesel migrations", "SQLite schema migrations", "Database schema synchronization", "commandrun"]
timestamp: 2026-12-15T14:29:05.169929+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The user ran a diagnostic command to compare the Diesel migration state in the SQLite database against the physical migration files in the persistence crate. This helps identify if pending migrations exist or if a specific 'drop' migration was correctly applied.

## Facts
- Total migrations recorded in __diesel_schema_migrations: 141
- Migration version 20260613000000 (drop_welcome_panes) is present in the database
- Database file path: $HOME/Library/Group Containers/2BBY89MBSN.dev.warp/Library/Application Support/dev.warp.WarpOss/warp.sqlite
- Discrepancy detected: Several migration files exist on disk that may not match the DB state or are being audited

## Concepts
- Diesel migrations
- SQLite schema migrations
- Database schema synchronization

## Files
- `~/Work/OpenWarp/crates/persistence/migrations/`

_Importance: 5 · Confidence: 1_
