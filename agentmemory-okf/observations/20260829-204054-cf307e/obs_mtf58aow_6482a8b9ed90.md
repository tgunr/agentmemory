---
type: Search
title: Searched Hermes agent directory structure
description: search_files on /Users/davec/.hermes with pattern *
resource: agentmemory://observation/obs_mtf58aow_6482a8b9ed90
tags: ["Hermes agent directory structure", "SQLite WAL journaling", "cron heartbeat and ticker state files", "per-profile agent state isolation", "search"]
timestamp: 2026-08-30T01:41:15.677104+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 3
confidence: 1
---
# Summary

A file search of /Users/davec/.hermes revealed a multi-profile agent installation with per-profile cron state (ticker/heartbeat/lock files), SQLite state databases using WAL journaling, cron job databases, log files, cached model data, and Python skills scripts. The structure shows profile-isolated state with shared cron infrastructure under /Users/davec/.hermes/cron.

## Facts
- Search returned 100 total files under /Users/davec/.hermes
- Profiles found: systems, shop, ranch, ollama, develop, cc, ai, personal
- Each profile has a cron subdirectory with ticker_last_success, ticker_heartbeat, and .tick.lock files
- State databases present: state.db, state.db-wal, state.db-shm across root and profiles
- Cron directory contains executions.db, jobs.json, notepad.db, usage_audit.jsonl, and output markdown files
- Logs directory contains errors.log, agent.log, desktop.log, gui.log, webui.log, mcp-stderr.log
- Skills directory includes autonomous-ai-agents/classify with Python scripts and __pycache__
- Cache and config files include provider_models_cache.json, reasoning_caps.json, roster.json, channel_directory.json

## Concepts
- Hermes agent directory structure
- SQLite WAL journaling
- cron heartbeat and ticker state files
- per-profile agent state isolation

## Files
- `/Users/davec/.hermes`
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/cron/executions.db`
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/profiles/ai/state.db`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `/Users/davec/.hermes/logs/agent.log`

_Importance: 3 · Confidence: 1_
