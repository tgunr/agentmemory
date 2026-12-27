---
type: Search
title: Locate TUI launch and entry.js bundle references in Python code
description: Exploring how the TUI bundle is launched and which modules reference ui-tui
resource: agentmemory://observation/obs_mu9i7tjd_52f1efc3f499
tags: ["TUI launch", "bundle staleness check", "process lifecycle", "search"]
timestamp: 2026-09-20T07:37:53.731626+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Searched Python files for entry.js/dist references and ui-tui mentions to understand TUI launching. The launch logic lives in main_tui_launch.py, which treats dist/entry.js as a prebuilt bundle and rebuilds only when stale. Other modules reference ui-tui for mirroring behavior or process lifecycle management.

## Facts
- hermes_cli/main_tui_launch.py manages the prebuilt bundle at ui-tui/dist/entry.js and checks mtime against source/config inputs
- main_tui_launch.py has a cold-start saver that skips rebuild when dist/entry.js is newer than TUI inputs
- hermes_cli/dashboard_procs.py references ui-tui children lifecycle and PTY close_all cleanup
- hermes_cli/clipboard.py and curses_ui.py mirror ui-tui TypeScript modules (clipboard.ts, fuzzy.ts)

## Concepts
- TUI launch
- bundle staleness check
- process lifecycle

## Files
- `hermes_cli/main_tui_launch.py`
- `hermes_cli/dashboard_procs.py`

_Importance: 4 · Confidence: 1_
