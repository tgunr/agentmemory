---
type: Search
title: Search for AGENTS.md/CLAUDE.md/GEMINI.md references in Python files
description: Searched *.py under /Users/davec/.hermes/hermes-agent for agent instruction file references
resource: agentmemory://observation/obs_muwdri87_4e04d49a4faf
tags: ["agent instruction files", "AGENTS.md", "CLAUDE.md", "context file sources", "Hermes agent", "search"]
timestamp: 2026-10-06T07:51:56.164695+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 4
confidence: 1
---
# Summary

A file search was performed across the Hermes agent codebase to find Python files referencing agent instruction files (AGENTS.md, CLAUDE.md, GEMINI.md). The search returned 217 total matches but was truncated at 40 results. Key references were found in scheduler_provider.py, methods_session.py, and openclaw migration scripts, indicating these instruction files are integrated into the agent's context, session, and migration systems.

## Facts
- Search pattern: AGENTS.md|CLAUDE.md|GEMINI.md
- Total matches: 217 (truncated, lower bound)
- Results truncated at 40; hint suggests using offset=40 or narrower pattern
- cron/scheduler_provider.py references gateway/AGENTS.md "One launch-home identity" at line 110-111
- tui_gateway/methods_session.py line 1454 references CLAUDE.md being ignored in context breakdown popover
- optional-skills/migration/openclaw-migration/scripts/openclaw_to_hermes.py references AGENTS.md and MEMORY.md migration at lines 1293, 1484-1485
- tui_gateway/server.py has a partial match around line 1934

## Concepts
- agent instruction files
- AGENTS.md
- CLAUDE.md
- context file sources
- Hermes agent

## Files
- `/Users/davec/.hermes/hermes-agent/cron/scheduler_provider.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_session.py`
- `/Users/davec/.hermes/hermes-agent/optional-skills/migration/openclaw-migration/scripts/openclaw_to_hermes.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
