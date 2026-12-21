---
type: CommandRun
title: Listed rare-category Hermes skills
description: skills_list with category filter "rare" returned 5 skills
resource: agentmemory://observation/obs_mun0ehk1_6616d96fbf32
tags: ["Hermes skills catalog", "rare skills", "session-transfer", "SessionDB API", "agent-context-migration", "commandrun"]
timestamp: 2026-09-29T18:27:58.175951+00:00
source: agentmemory
session_id: 20260929_130141_613c62
importance: 3
confidence: 1
---
# Summary

The agent queried the rare skills catalog and received five rare-category Hermes skills covering context migration, kanban multi-agent orchestration, session transfer between profiles, skill library maintenance, and webhook subscriptions. The session-transfer skill specifically addresses a workaround for GitHub issue #8650 where `hermes sessions import` is missing.

## Facts
- Tool skills_list was called with input {"category": "rare"}
- Response success: true, count: 5, categories: ["rare"]
- Skill "agent-context-migration": maps and migrates coding-agent rules, instructions, skills, and memories into Hermes context files, memory, or skills
- Skill "kanban": Kanban multi-agent workflow (orchestrator decomposition, fan-out, dependency linking, profile discovery; worker pitfalls: handoffs, retries, workspace handling, stuck workers)
- Skill "session-transfer": transfers individual sessions between Hermes profiles using SessionDB API and SQLite; works around missing `hermes sessions import` command (GitHub issue #8650)
- Skill "skill-library-maintenance": curates class-level skills; never edit protected ones
- Skill "webhook-subscriptions": webhook subscriptions for event-driven agent runs

## Concepts
- Hermes skills catalog
- rare skills
- session-transfer
- SessionDB API
- agent-context-migration

_Importance: 3 · Confidence: 1_
