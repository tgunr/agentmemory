---
type: FileRead
title: Read TUI launch argv and prebuilt bundle handling
description: hermes_cli/main_tui_launch.py lines 533-597
resource: agentmemory://observation/obs_mufd4id1_000ffc8d2a25
tags: ["TUI launch", "prebuilt bundle", "Termux optimization", "fileread"]
timestamp: 2026-09-24T10:01:58.257543+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

This section defines how Hermes chooses between a prebuilt TUI bundle and source-based npm build. It handles environment overrides, workspace setup, dependency installation, Termux-specific rebuild optimization, and dev-mode prebuilds.

## Facts
- _make_tui_argv builds Node command and working directory for TUI launch.
- --dev is rejected when HERMES_TUI_DIR is set because prebuilt TUI has no source.
- Prebuilt bundle paths are checked before _ensure_tui_workspace: HERMES_TUI_DIR/dist/entry.js, then _find_bundled_tui().
- Source workspace is ensured only when no external TUI directory is configured.
- Termux startup uses freshness checks to skip expensive npm install/build when possible.
- Dev mode prebuilds packages/hermes-ink before running src/entry.tsx via tsx.

## Concepts
- TUI launch
- prebuilt bundle
- Termux optimization

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main_tui_launch.py`

_Importance: 3 · Confidence: 1_
