---
type: CommandRun
title: Located OpenWarp model selection in SQLite and models-dev.json
description: Inspected OpenWarp state/stream stores and warp.sqlite for kilo-auto/balanced persistence
resource: agentmemory://observation/obs_muct84b6_7b5d3ce845fa
tags: ["SQLite schema inspection", "model selection persistence", "OpenWarp local data stores", "grep string search", "commandrun"]
timestamp: 2026-09-22T15:09:21.999878+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

The agent inspected OpenWarp local data stores to determine where the kilo-auto/balanced model selection is persisted. The string exists in warp.sqlite and models-dev.json but not in the state_store or stream_store directories, which suggests model configuration is stored in the app database and a models JSON file rather than the memory/stream binaries.

## Facts
- /Users/davec/.openwarp/data/state_store.db/ contains mem%3Aaccess.bin, mem%3Ahealth.bin, mem%3Aindex%3Abm25.bin, mem%3Aobs%3Ademo_mpbiq4pm_4d790f7b673f.bin, mem%3Aobs%3Ademo_mpbiq4pm_cdbfd7b0001a.bin, mem%3Aobs%3Ademo_mpbiq4pm_fd6c5a874a20.bin, and mem%3Asessions.bin.
- /Users/davec/.openwarp/data/stream_store/ contains stream%3Amem-live%3Ademo_mpbiq4pm_4d790f7b673f.bin, stream%3Amem-live%3Ademo_mpbiq4pm_cdbfd7b0001a.bin, stream%3Amem-live%3Ademo_mpbiq4pm_fd6c5a874a20.bin, and stream%3Amem-live%3Aviewer.bin.
- warp.sqlite contains tables including __diesel_schema_migrations, windows, tabs, pane_nodes, pane_branches, blocks, app, users, workflows, notebooks, folders, object_metadata, commands, pane_leaves, terminal_panes, notebook_panes, user_profiles, cloud_objects_refreshes, generic_string_objects, object_actions, server_experiments, env_var_collection_panes, workflow_panes, ai_queries, current_user_information, object_permissions, teams, workspaces, workspace_teams, and settings_panes; the .tables output also includes active_mcp_servers, agent_conversations, ignored_suggestions, ssh_nodes, agent_tasks, mcp_environment_variables, ssh_servers, ai_document_panes, mcp_server_installations, ai_memory_panes, mcp_server_panes, team_members, team_settings, ambient_agent_panes, welcome_panes, code_pane_tabs, code_panes, code_review_panes, panels, project_rules, and projects.
- grep -rl for kilo-auto/balanced found it only in /Users/davec/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite and /Users/davec/Library/Application Support/dev.openwarp.OpenWarp/models-dev.json; no matches were reported under /Users/davec/.openwarp/data/.
- The table query used a head -30 limit, so the listed table set is truncated in that query while the initial .tables output showed additional tables.

## Concepts
- SQLite schema inspection
- model selection persistence
- OpenWarp local data stores
- grep string search

## Files
- `/Users/davec/.openwarp/data/state_store.db/`
- `/Users/davec/.openwarp/data/stream_store/`
- `/Users/davec/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite`
- `/Users/davec/Library/Application Support/dev.openwarp.OpenWarp/models-dev.json`

_Importance: 4 · Confidence: 1_
