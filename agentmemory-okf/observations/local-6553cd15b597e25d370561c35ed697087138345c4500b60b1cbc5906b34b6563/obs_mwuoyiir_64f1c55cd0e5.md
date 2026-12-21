---
type: FileRead
title: Reference: Hermes Desktop projects sidebar grouping and diagnostics
description: Read of projects-sidebar-grouping.md covering status bar, sidebar grouping, projects.db, RPC, and stale backend symptoms
resource: agentmemory://observation/obs_mwuoyiir_64f1c55cd0e5
tags: ["Hermes Desktop", "sidebar grouping", "project tree", "projects.db", "projects RPC", "stale backend", "ui-preferences.json", "fileread"]
timestamp: 2026-11-24T12:49:11.235281+00:00
source: agentmemory
session_id: local-6553cd15b597e25d370561c35ed697087138345c4500b60b1cbc5906b34b6563
importance: 3
confidence: 1
---
# Summary

The reference document explains that missing project rows in the Hermes Desktop are frequently a grouping preference (date vs project) rather than a bug, and maps the data sources for status bar, sidebar, projects.db, and project RPCs. It also details how raw-id group headers and stale 503 backend responses are diagnosed, including the need to restart the long-lived backend process.

## Facts
- Status bar items are ids only (command-center, gateway-switcher, profile-switcher, gateway-health, free-tier, workspace-cwd, agents, cron, webhooks, running-timer, context-usage, cache-hit-rate, tokens-per-second, session-timer, plan-usage, terminal); there is no projects item, defined in apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx.
- Status bar visibility lives in ~/.hermes/ui-preferences.json under values["hermes.desktop.statusbarHidden.v2"] as a JSON array of ids; a hidden item looks identical to a missing feature.
- The workspace chip is the workspace-cwd item, labeling the focused session's project via projectNameForCwd or the cwd leaf ("Desktop"), and is hidden when there is no current cwd.
- Sidebar projects group the project over $projectTree; SIDEBAR_GROUPING_ORDER = ['date','project','status','profile'] in store/layout.ts and view.cycleSidebarGrouping walks it.
- Grouping persists in ~/.hermes/ui-preferences.json under values["hermes.desktop.sidebarGrouping"] and values["hermes.desktop.sidebarGrouping.allProfiles"], defaulting to date; editing the file is enough for cosmetics but the app rewrites it on quit.
- Project data is in <HERMES_HOME>/projects.db per profile with tables projects, project_folders, and project_meta (active_id, repo_discovery_policy).
- Project RPCs are projects.tree, projects.list, and projects.project_sessions, served per profile by the live backend in tui_gateway/methods_projects.py.
- With sidebarGrouping = date the sidebar legitimately shows no project rows and the status bar has nothing project-shaped, so "I see no projects" is often a preference rather than a bug; flip to project or cycle grouping before reading renderer code.
- Group headers render from the tree node's label field ("Home", "Hermes", "WebSite"), not name; raw ids like p_4045d7fe or p_b4b1cb2e mean the client has ids but no matching node, i.e. $projectTree never loaded or session-to-project owner mapping resolves to an id absent from the cached tree.
- If a probe returns labelled nodes, the backend is fine and the defect is client-side, such as label lookup or a stale active_id in project_meta that may point at a project the tree no longer lists.
- Two headers with the same label (two "Home" rows) is a different case: one is a synthetic bucket, not a projects.db row (see §6).
- A stale backend silently serves the old RPC surface; ~/.hermes/logs/desktop.log shows 503 with detail "Restart required: This process is running code from <old-sha> but the checkout on disk is now <new-sha>. The model picker would risk a stale-module crash — restart this Hermes process to load the new code".
- The window re-attaches to the same long-lived backend on relaunch, so quitting the app does not replace it; find the osascript/JXA launcher, the backend python, and its child (ps -Ao pid,ppid,lstart,command | grep "import os, re, sys") and kill them.

## Concepts
- Hermes Desktop
- sidebar grouping
- project tree
- projects.db
- projects RPC
- stale backend
- ui-preferences.json

## Files
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/references/projects-sidebar-grouping.md`

_Importance: 3 · Confidence: 1_
