---
type: FileRead
title: Status bar preference defaults and storage migration
description: Read store/statusbar-prefs.ts for visibility and hidden statusbar item behavior.
resource: agentmemory://observation/obs_mv2p13rd_42fd74c23a31
tags: ["status bar preferences", "persistentAtom", "modeBound store", "storage migration", "hidden item defaults", "sanitizing JSON codec", "VS Code workbench.statusBar.visible", "fileread"]
timestamp: 2026-10-10T17:53:56.802885+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

The read shows how desktop statusbar visibility and per-item hidden ids are persisted and migrated across v1 and v2 storage keys. It matters because defaults and the explicit hidden-set encoding determine whether new statusbar items appear and whether users lose their preferences on upgrade.

## Facts
- The file defines whole-bar visibility via persistentAtom key hermes.desktop.statusbarVisible.v2 with default true, using Codecs.bool, wrapped by modeBound('statusbarVisible', ...) and toggleStatusbarVisible().
- Hiding the bar unmounts it and its 15s status poll; recovery is the view.toggleStatusbar keybind or the ⌘K row, not the bar itself. Simple mode hides the bar without changing this preference.
- STATUSBAR_HIDDEN_BY_DEFAULT lists agents, cache-hit-rate, context-usage, cron, running-timer, session-timer, system-resources, terminal, tokens-per-second, and webhooks; route shortcuts and terminal toggle start hidden while the approval pill stays visible.
- Hidden ids are stored as an explicit hidden set under hermes.desktop.statusbarHidden.v2 using Codecs.json with sanitizeHiddenIds, so an empty array is preserved and means everything is visible; using an explicit hidden set also means items added later appear for existing users.
- legacyHiddenSeed reads hermes.desktop.statusbarHidden, returns defaults when absent or invalid JSON, sanitizes to non-empty string ids, and filters out approval-mode; missing or legacy v1 hidden state seeds defaults.
- The v1 visible key hermes.desktop.statusbarVisible is deliberately not seeded into v2, so existing installs return to visible once and can hide it again; v1 statusbarHidden seeded with approval-mode is migrated by removing that id.

## Concepts
- status bar preferences
- persistentAtom
- modeBound store
- storage migration
- hidden item defaults
- sanitizing JSON codec
- VS Code workbench.statusBar.visible

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/statusbar-prefs.ts`

_Importance: 3 · Confidence: 1_
