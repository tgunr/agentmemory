---
type: CommandRun
title: Searched Hermes SQLite databases and filesystem for agentmemory stores
description: Ran terminal command to locate session DBs and agentmemory directories
resource: agentmemory://observation/obs_mxxxdluu_fe45c61fb5d8
tags: ["agentmemory", "Hermes SQLite database", "filesystem search", "commandrun"]
timestamp: 2026-12-21T23:47:53.190282+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 5
confidence: 1
---
# Summary

A terminal command searched Hermes SQLite state databases for sessions matching specific IDs and enumerated agentmemory-related plugin and data directories. The database query returned no matches, but the filesystem scan revealed multiple agentmemory stores across ~/.hermes, ~/.agentmemory, /Users/davec/data/agentmemory, and Trash locations. This helps locate where agentmemory data persists for the Hermes system.

## Facts
- Command ran for 10029 ms with exit code 0 and no error
- SQLite search targeted ~/.hermes/state.db, profiles, retired DBs, and state.db.1.db for session IDs containing 9d73e929 or local-3
- No matching session rows were returned from the SQLite query
- agentmemory plugin directories found under ~/.hermes/plugins and ~/.hermes/skills
- agentmemory filesystem locations include /Users/davec/.agentmemory, /Users/davec/data/agentmemory, and trash copies

## Concepts
- agentmemory
- Hermes SQLite database
- filesystem search

## Files
- `/Users/davec/.agentmemory`
- `/Users/davec/data/agentmemory`
- `/Users/davec/.hermes/plugins/agentmemory_observer`
- `/Users/davec/.hermes/skills/software-development/okf-agentmemory-index`
- `/Users/davec/.hermes/skills/integrations/kilo-agentmemory-integration`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration`

_Importance: 5 · Confidence: 1_
