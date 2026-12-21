---
type: Search
title: projects.db architecture across desktop frontend and CLI server
description: Grep of hermes-agent repo reveals per-profile SQLite store usage patterns in desktop and hermes_cli code
resource: agentmemory://observation/obs_mvxqd7ow_9f77a39de124
tags: ["projects.db per-profile SQLite store", "auto-discovered git repo project vs explicit projects.db row", "project id scoping to backend/profile", "projects.changed background sync event", "cross-profile kanban dispatcher with absolute repo path", "backup inclusion of per-profile DB", "search"]
timestamp: 2026-11-01T11:12:12.838106+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 7
confidence: 1
---
# Summary

A grep was run to map where the per-profile projects.db store is referenced across the Hermes desktop app and the Python CLI/server code. The results show projects.db is the shared source of truth for explicit projects, while auto-discovered git repos exist as synthetic rows without a DB record, and ids are scoped to a single backend/profile. This matters for any change touching project creation, sync events, or cross-profile dispatch.

## Facts
- Desktop frontend files referencing projects.db: apps/desktop/src/types/hermes.ts (comment mirrors hermes_cli.projects_db.Project.to_dict()), store/projects.ts, store/project-scope.ts, store/profile.ts, store/gateway-switch.ts, app/contrib/hooks/use-background-sync.ts (+ test), app/chat/sidebar/projects/overview-row.tsx, workspace-groups.ts, project-menu.test.tsx
- Server side: hermes_cli/projects_db.py defines projects_db_path() returning the per-profile path ($HERMES_HOME/projects.db); projects_cmd.py imports hermes_cli.projects_db as pdb for CLI project commands
- cli_session_mixin.py imports projects_db and wraps access in try/except so an unreadable projects.db must not take the REPL down
- kanban_db.py links tasks to projects via hermes_cli.projects_db (_resolve_project_link), notes worker profiles have their own projects.db, and uses an absolute stored repo path so the cross-profile dispatcher needs no projects.db access
- backup.py includes "projects.db" in the per-profile backup list
- use-background-sync.ts watches the projects.changed event for external writes (CLI `hermes projects create`, other windows) and comments note processes that never open the UI still write projects.db
- Project ids belong to ONE backend's projects.db; switching profile or gateway invalidates scopes/ids, and auto-discovered git repo roots are synthetic projects with no projects.db row

## Concepts
- projects.db per-profile SQLite store
- auto-discovered git repo project vs explicit projects.db row
- project id scoping to backend/profile
- projects.changed background sync event
- cross-profile kanban dispatcher with absolute repo path
- backup inclusion of per-profile DB

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_cmd.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_session_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/backup.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/project-scope.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/gateway-switch.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/hooks/use-background-sync.ts`

_Importance: 7 · Confidence: 1_
