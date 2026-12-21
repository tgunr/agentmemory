---
type: CommandRun
title: Listed all tables in Warp SQLite database
description: Inspected /Users/davec/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite schema
resource: agentmemory://observation/obs_mucikx1s_c2acc546dabc
tags: ["SQLite database inspection", "Warp AI terminal schema", "Diesel ORM migrations", "commandrun"]
timestamp: 2026-09-22T10:11:23.340282+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Warp AI terminal application's SQLite database, listing all tables through both .tables and sqlite_master. The schema reveals an AI-integrated terminal with agent conversations, MCP server management, SSH connections, notebooks, pane/branch/window management, teams, workspaces, and projects. The __diesel_schema_migrations table confirms the application uses Diesel ORM for database schema management.

## Facts
- Database path: /Users/davec/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite
- Command used: sqlite3 .tables and SELECT name FROM sqlite_master WHERE type='table'
- Exit code: 0, no errors
- Schema includes agent_conversations, agent_tasks, mcp_server_panes, mcp_server_installations, mcp_environment_variables, active_mcp_servers
- Schema includes ssh_nodes, ssh_servers, notebooks, notebook_panes, terminal_panes, ai_document_panes, ai_memory_panes, ai_queries
- Schema includes workspaces, workspace_teams, teams, team_members, team_settings, projects, project_rules
- Schema includes windows, tabs, pane_nodes, pane_branches, pane_leaves, panels, blocks, app, users, user_profiles, current_user_information
- Schema includes workflows, workflow_panes, commands, settings_panes, welcome_panes, ignored_suggestions, cloud_objects_refreshes, object_metadata, object_actions, object_permissions, generic_string_objects, server_experiments, env_var_collection_panes, ambient_agent_panes, code_review_panes, code_panes, code_pane_tabs
- Presence of __diesel_schema_migrations and sqlite_sequence tables indicates Diesel ORM usage

## Concepts
- SQLite database inspection
- Warp AI terminal schema
- Diesel ORM migrations

## Files
- `/Users/davec/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite`

_Importance: 4 · Confidence: 1_
