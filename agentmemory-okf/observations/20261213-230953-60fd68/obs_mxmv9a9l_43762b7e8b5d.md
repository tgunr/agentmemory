---
type: CommandRun
title: System audit of Hermes AI profiles and sessions
description: Investigating launch agents, session distribution, and database state
resource: agentmemory://observation/obs_mxmv9a9l_43762b7e8b5d
tags: ["system audit", "SQLite session management", "launchd profile management", "Hermes profiles", "commandrun"]
timestamp: 2026-12-14T06:03:04.377963+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The agent executed a diagnostic shell script to audit the Hermes environment. It analyzed how different interfaces (TUI, CLI, WebUI, Desktop) interact with AI profiles and inspected the SQLite state database for recent session activity.

## Facts
- LaunchAgents/bin references to profiles (ollama, worker, designer, ai) were not found in typical locations.
- AI session counts by source: tui (41), cron (29), desktop (17), cli (8), webui (8).
- Cron jobs handle the majority of 'monitor' or 'briefing' type sessions (28 out of 29).
- The directory <~/.hermes/_retired> does not exist.
- Database located at <~/.hermes/profiles/ai/state.db> contains session history.

## Concepts
- system audit
- SQLite session management
- launchd profile management
- Hermes profiles

## Files
- `~/.hermes/profiles/ai/state.db`

_Importance: 4 · Confidence: 1_
