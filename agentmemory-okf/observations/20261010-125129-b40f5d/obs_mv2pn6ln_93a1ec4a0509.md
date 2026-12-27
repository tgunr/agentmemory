---
type: Search
title: Scanned Hermes localStorage LevelDB for statusbar/project strings
description: Recovered statusbar visibility state, workspace/project keys, and session-context design notes
resource: agentmemory://observation/obs_mv2pn6ln_93a1ec4a0509
tags: ["LevelDB", "localStorage", "statusbar", "session context", "workspace", "project switcher", "Hermes desktop", "search"]
timestamp: 2026-10-10T18:11:06.918353+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 5
confidence: 1
---
# Summary

The scan of Hermes' Chromium localStorage LevelDB recovered statusbar visibility state and desktop workspace/project keys. It also surfaced embedded investigation notes about a unified session-context status bar chip and stashed WIP after rebase/reset.

## Facts
- Scanned ~/Library/Application Support/Hermes/Local Storage/leveldb for ASCII and UTF-16 strings matching statusbar, hermes.desktop, workspace, or project.
- Matched files included 012640.ldb, 012641.ldb, 029832.ldb, 029834.ldb, and 029835.log.
- Found localStorage keys including hermes.desktop.workspace-cwd, agentsGroupedByWorkspace, sessionTiles.v2, panesFlipped, previewTabs.v2, threadScroll.v1.profile.default.remote.http%3A%2F%2F127.0.0.1%3A52521.default, and toolView.hideCodeDiffs.
- Found STATUSBAR_HIDDEN_BY and STATUSBAR_HIDDEN_BY_DEFAULT; workspace-cwd is not hidden by default, and the status bar can be hidden by right-clicking it.
- Found project/workspace strings including projects/UV9, projects/CarltonCrafted, /Volumes/projects/CarltonCrafted/EH mockups/home.htm, and a CarltonCrafted task description.
- Found design notes describing a unified "Session context" statusbar chip replacing separate gateway, profile, and project chips, with a popup containing Gateway/Profile/Project sections.
- Notes indicate WIP was stashed, then a rebase/reset occurred, and the user dislikes horizontal/cluttered status bars.

## Concepts
- LevelDB
- localStorage
- statusbar
- session context
- workspace
- project switcher
- Hermes desktop

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/012640.ldb`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/012641.ldb`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/029832.ldb`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/029834.ldb`
- `~/Library/Application Support/Hermes/Local Storage/leveldb/029835.log`

_Importance: 5 · Confidence: 1_
