---
type: Search
title: Hermes Desktop Projects sidebar and layout editor docs
description: Web search for Hermes Agent desktop Projects folder editor documentation
resource: agentmemory://observation/obs_mxyhdvq5_826da0921584
tags: ["Hermes Desktop", "Projects sidebar", "repo_scan_roots config", "layout editor", "Git worktrees", "config.yaml", "search"]
timestamp: 2026-12-22T09:07:58.301438+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

A web search returned Hermes Desktop documentation describing the native desktop app's Projects sidebar, project scanning via repo_scan_roots, and layout editor shortcuts. This information is relevant for understanding how desktop projects map folders, sessions, and Git worktrees, and for configuring project discovery and window layout.

## Facts
- Hermes Desktop is a native app (hermes desktop) built on the same agent core as the CLI and gateway, sharing config, API keys, sessions, skills, and memory.
- The Projects sidebar discovers local Git repositories by scanning the home directory to a bounded depth, configurable per agent under Settings → Workspace or in config.yaml via repo_scan_roots.
- Grouping by Projects previews each project row's three most recent sessions; projects can be reordered by dragging a row or using Move up / Move down.
- The initial project directory can be set with hermes desktop --cwd <path> or the HERMES_DESKTOP_CWD environment variable.
- The layout editor opens via the titlebar button or Cmd/Ctrl+Shift+\ and is also under Settings → Appearance → Window & Layout and as Simple mode in the command palette.
- A workspace menu offers Open containing folder only when the focused session runs locally; remote sessions use Reveal in filetree instead.
- In the Hermes docs, projects are named sets of folders with a colour and glyph, chats run in the primary folder and read its context files such as AGENTS.md, and chats are grouped by lane (main checkout branch, linked git worktree, Board card worktrees).
- Project API operations include projects.update with id plus optional name, description, icon, color, board_slug, and projects.add_folder with id, path, is_primary.

## Concepts
- Hermes Desktop
- Projects sidebar
- repo_scan_roots config
- layout editor
- Git worktrees
- config.yaml

## Files
- `https://hermes-agent.nousresearch.com/docs/user-guide/desktop`
- `https://github.com/vburojevic/hermes/blob/main/docs/projects.md`

_Importance: 3 · Confidence: 1_
