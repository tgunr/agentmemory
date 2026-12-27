---
type: CommandRun
title: Grep for projects.db references in Hermes agent codebase
description: Python execute_code tool searched for projects.db across .py files
resource: agentmemory://observation/obs_mupx0s35_9e1d41b3c42e
tags: ["projects.db per-profile project store", "Hermes home directory path resolution", "Python module import pattern", "commandrun"]
timestamp: 2026-10-01T19:16:38.317341+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

Executed Python code via subprocess to grep for "projects.db" references across the Hermes agent Python codebase, filtering out test-related lines. The results show projects.db is the per-profile project store, centrally defined in hermes_cli/projects_db.py and imported as pdb/_pdb across project_tools.py, profiles.py, chat_workspaces.py, projects_cmd.py, kanban_db.py, backup.py, and plugin_api.py.

## Facts
- projects.db path is $HERMES_HOME/projects.db, defined in projects_db.py:23-25
- projects_db_path() returns get_hermes_home() / "projects.db"
- projects_db.py line 133 opens DB via open_db(path, db_label="projects.db", foreign_keys=True, initialize=_initialize)
- Imported as `projects_db as pdb` in project_tools.py (lines 50,78,89,109,136), chat_workspaces.py:45, projects_cmd.py:9, plugin_api.py:1339,1350
- Imported as `projects_db as _pdb` in kanban_db.py lines 1144,1436
- Referenced in backup.py:1064 as per-profile project store
- Referenced in profiles.py:717 and kanban_db.py lines 889,1137,1138,1177,1281
- Search excluded lines containing "test" (case insensitive)

## Concepts
- projects.db per-profile project store
- Hermes home directory path resolution
- Python module import pattern

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`
- `/Users/davec/.hermes/hermes-agent/tools/project_tools.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/chat_workspaces.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/profiles.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_cmd.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/backup.py`
- `/Users/davec/.hermes/hermes-agent/plugins/kanban/dashboard/plugin_api.py`

_Importance: 3 · Confidence: 1_
