---
type: CommandRun
title: Inspected OpenWarp SQLite tables for model/agent storage
description: Local dev.openwarp.OpenWarp warp.sqlite schema scan
resource: agentmemory://observation/obs_muctc3x8_4dad0b496ac5
tags: ["SQLite schema inspection", "sqlite_master table discovery", "OpenWarp local database", "agent conversation/task storage", "commandrun"]
timestamp: 2026-09-22T15:12:28.122254+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

Inspected the local OpenWarp SQLite database to find schema locations related to models, BYOP, agents, or providers. The database is broad and workflow-oriented, but the name-based query identified only agent_conversations, agent_tasks, and ambient_agent_panes as candidates for agent-related storage. This gives a concrete schema starting point for follow-up queries into those tables.

## Facts
- Read-only SQLite inspection of /Users/davec/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite using sqlite3; command exited 0 with no error.
- Ran .tables and a sqlite_master query for tables whose names contain model, byop, agent, or provider.
- Only agent_conversations, agent_tasks, and ambient_agent_panes matched the model/byop/agent/provider name filters.
- Full table list includes __diesel_schema_migrations, folders, server_experiments, active_mcp_servers, generic_string_objects, settings_panes, agent_conversations, ignored_suggestions, ssh_nodes, agent_tasks, mcp_environment_variables, ssh_servers, ai_document_panes, mcp_server_installations, tabs, ai_memory_panes, mcp_server_panes, team_members, ai_queries, notebook_panes, team_settings, ambient_agent_panes, notebooks, teams, app, object_actions, terminal_panes, blocks, object_metadata, user_profiles, cloud_objects_refreshes, object_permissions, users, code_pane_tabs, pane_branches, welcome_panes, code_panes, pane_leaves, windows, code_review_panes, pane_nodes, workflow_panes, commands, panels, workflows, current_user_information, project_rules, workspace_teams, env_var_collection_panes, projects, workspaces.

## Concepts
- SQLite schema inspection
- sqlite_master table discovery
- OpenWarp local database
- agent conversation/task storage

## Files
- `/Users/davec/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite`

_Importance: 2 · Confidence: 1_
