---
type: CommandRun
title: Session cwd overlap analysis across Hermes state databases
description: post_tool_call execute_code hook comparing develop vs default session databases
resource: agentmemory://observation/obs_mupx1rzl_49b53499fa24
tags: ["SQLite database query", "session cwd overlap analysis", "Hermes state database inspection", "commandrun"]
timestamp: 2026-10-01T19:17:24.846655+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Ran a Python diagnostic script through the execute_code tool to assess session cwd overlap risk between the Hermes develop profile state database and the default state database. The script counted sessions per cwd prefix in both databases and revealed significant overlap at /Users/davec (3 develop vs 583 default sessions), indicating potential session collision risk for shared working directories. Other project-specific cwd paths appear only in the develop database.

## Facts
- Connected to /Users/davec/.hermes/profiles/develop/state.db and /Users/davec/.hermes/state.db SQLite databases
- Queried sessions table for DISTINCT cwd values where cwd is not null or empty
- Found 8 distinct develop cwd prefixes including /Users/davec, /Volumes/AI, /Volumes/davec, and project paths
- /Users/davec shows highest overlap risk: 3 develop sessions vs 583 default sessions sharing that cwd prefix
- Several project cwd paths exist only in develop database with zero default sessions
- Execution completed in 0.06 seconds with exit code 0 and 688 bytes of stdout

## Concepts
- SQLite database query
- session cwd overlap analysis
- Hermes state database inspection

## Files
- `/Users/davec/.hermes/profiles/develop/state.db`
- `/Users/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
