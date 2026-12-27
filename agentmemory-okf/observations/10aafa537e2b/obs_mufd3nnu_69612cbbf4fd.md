---
type: Search
title: Search for HERMES_TUI env var usage in main_tui_launch.py
description: Grep across hermes_cli/main_tui_launch.py for HERMES_TUI references
resource: agentmemory://observation/obs_mufd3nnu_69612cbbf4fd
tags: ["TUI launch", "environment variables", "HERMES_TUI", "search"]
timestamp: 2026-09-24T10:01:18.470927+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

A grep for HERMES_TUI in hermes_cli/main_tui_launch.py surfaced all environment variables involved in launching the TUI, covering build, directory selection, session state, provider/toolset/skills/query/image/checkpoint/turn/progress settings, resume hand-off, and the top-level mode toggle.

## Facts
- File: hermes_cli/main_tui_launch.py
- HERMES_TUI_FORCE_BUILD controls rebuild behavior (line 309)
- HERMES_TUI_DIR selects prebuilt TUI directory (line 539)
- HERMES_TUI_ACTIVE_SESSION_FILE set at line 756
- Env vars passed to TUI include HERMES_TUI_PROVIDER, HERMES_INFERENCE_PROVIDER, HERMES_TUI_TOOLSETS, HERMES_TUI_SKILLS, HERMES_TUI_QUERY, HERMES_TUI_IMAGE, HERMES_TUI_CHECKPOINTS, HERMES_TUI_PASS_SESSION_ID, HERMES_TUI_MAX_TURNS, HERMES_TUI_TOOL_PROGRESS (lines 773-780)
- HERMES_TUI_RESUME is internal hand-off managed at lines 793-799
- HERMES_TUI=1 enables TUI mode (line 871), referenced in docstring at line 856

## Concepts
- TUI launch
- environment variables
- HERMES_TUI

## Files
- `hermes_cli/main_tui_launch.py`

_Importance: 2 · Confidence: 1_
