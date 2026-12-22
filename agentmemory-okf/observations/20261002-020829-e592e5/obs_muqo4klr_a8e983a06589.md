---
type: CommandRun
title: Synced discovered_repos from shop DB into cc DB and captured board.json state
description: Hermes profiles database merge via sqlite3 ATTACH
resource: agentmemory://observation/obs_muqo4klr_a8e983a06589
tags: ["SQLite ATTACH", "database sync / data migration", "Hermes profiles", "kanban board config", "commandrun"]
timestamp: 2026-10-02T07:55:24.876884+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to synchronize discovered repository records from the shop profile database into the cc profile database using SQLite ATTACH. Ten rows were merged via INSERT OR IGNORE, bringing cc.discovered_repos to 10 total. The command also captured the pre-change state of the default kanban board configuration for reference.

## Facts
- ATTACHed /Users/davec/.hermes/profiles/shop/projects.db as src to the cc projects.db
- INSERT OR IGNORE merged root,label,last_seen from src.discovered_repos into cc.discovered_repos
- changes() returned 10, indicating 10 rows inserted
- cc.discovered_repos now contains 10 total rows
- Copied kanban/boards/default/board.json to /tmp/hv-board-before.json
- board.json shows slug "default", default_workdir "/Users/davec/Work/spotlights/DXF", project_id "p_770c6748", archived false

## Concepts
- SQLite ATTACH
- database sync / data migration
- Hermes profiles
- kanban board config

## Files
- `/Users/davec/.hermes/profiles/cc/projects.db`
- `/Users/davec/.hermes/profiles/shop/projects.db`
- `/Users/davec/.hermes/kanban/boards/default/board.json`
- `/tmp/hv-board-before.json`

_Importance: 5 · Confidence: 1_
