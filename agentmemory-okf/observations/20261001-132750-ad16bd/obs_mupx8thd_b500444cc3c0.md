---
type: discovery
title: No kanban board databases found at expected path
description: hermes kanban list returned empty and /Users/davec/.hermes/kanban/boards/*/*.db glob matched nothing
resource: agentmemory://observation/obs_mupx8thd_b500444cc3c0
tags: ["kanban board discovery", "hermes CLI", "SQLite task storage", "discovery"]
timestamp: 2026-10-01T19:22:53.375198+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

The inspection found zero kanban board databases under /Users/davec/.hermes/kanban/boards/ and no tasks assigned to "develop" via the CLI. Either the kanban data lives elsewhere, the board directory structure differs, or there are simply no tasks yet. Further investigation of the hermes directory layout is needed.

## Facts
- hermes kanban list --limit 200 produced no output lines mentioning "develop"
- glob.glob("/Users/davec/.hermes/kanban/boards/*/*.db") returned no files
- Script completed successfully (exit 0) but printed no board DBs or tasks
- Execution took 1.75s in session kernel (execution_count 6)

## Concepts
- kanban board discovery
- hermes CLI
- SQLite task storage

## Files
- `/Users/davec/.hermes/kanban/boards/`

_Importance: 4 · Confidence: 1_
