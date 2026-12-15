---
type: Search
title: Search for 'tui' pattern in main.py
description: Analyzing TUI interface implementation and dependency management
resource: agentmemory://observation/obs_mtk3vkmm_812e804c2766
tags: ["TUI (Terminal User Interface)", "npm workspaces", "CLI interface selection", "dependency management", "search"]
timestamp: 2026-09-02T13:02:13.290429+00:00
source: agentmemory
session_id: 20260902_080058_7236d7
importance: 5
confidence: 1
---
# Summary

A search for "tui" in the main entry point reveals extensive logic for managing the Terminal User Interface. This includes interface selection logic, npm workspace management for the `ui-tui` package, and mechanisms to ensure the TUI dependencies are installed and built.

## Facts
- The CLI supports both "cli" and "tui" interfaces.
- TUI activation is controlled via `--tui` flag or `HERMES_TUI=1` environment variable.
- TUI implementation involves an `ui-tui` npm workspace.
- Functions exist to handle TUI installation, rebuilding, and workspace symlinking (e.g., `_tui_need_npm_install`, `_tui_need_rebuild`).
- The TUI entry point is typically located at `ui-tui/dist/entry.js` or `tui_dist/entry.js`.

## Concepts
- TUI (Terminal User Interface)
- npm workspaces
- CLI interface selection
- dependency management

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main.py`

_Importance: 5 · Confidence: 1_
