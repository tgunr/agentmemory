---
type: CommandRun
title: SQLite query of Hermes session models and billing providers
description: Ran against ~/.hermes/state.db to list non-cron, recent sessions grouped by model and provider
resource: agentmemory://observation/obs_mtydnsht_eb45da658e43
tags: ["SQLite database query", "session tracking", "model billing provider", "Hermes state database", "commandrun"]
timestamp: 2026-09-12T12:44:52.862337+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A terminal command queried the Hermes state database to inspect recent non-cron sessions, grouped by model and billing provider. kilocode is the dominant billing provider, with kilo-auto/efficient being the most recently and frequently used model. The results help understand which models and providers are actively being used in the system.

## Facts
- Database: ~/.hermes/state.db, table: sessions, filtered archived=0 and id NOT LIKE 'cron_%'
- Top model: kilo-auto/efficient with billing provider kilocode, 21 sessions, last active 2026-09-12 07:44:05
- kilo-auto/free (kilocode) has 29 sessions but last active 2026-09-10
- Other providers observed: nous, custom, moa, ollama-launch; some rows have empty billing_provider
- Exit code 0, no error returned

## Concepts
- SQLite database query
- session tracking
- model billing provider
- Hermes state database

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
