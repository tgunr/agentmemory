---
type: FileRead
title: Read web_server_chat.py _resolve_chat_argv function
description: Lines 300-365 of hermes_cli/web_server_chat.py
resource: agentmemory://observation/obs_mufd43tk_2422cce3f9bf
tags: ["chat PTY spawning", "profile scoping", "env propagation", "subprocess environment", "fileread"]
timestamp: 2026-09-24T10:01:39.413203+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Read the `_resolve_chat_argv` function which constructs the command-line arguments, working directory, and environment variables for spawning the chat PTY process. It handles profile scoping, workspace selection, resume sessions, and gateway attachment with careful env propagation.

## Facts
- Function `_resolve_chat_argv` resolves argv, cwd, and env for the chat PTY (`hermes --tui`)
- Parameters: resume, sidecar_url, profile, active_session_file, workspace_cwd
- resume is passed via `HERMES_TUI_RESUME` env var (ui-tui does not parse argv), resolved to newest descendant
- `HERMES_TUI_GATEWAY_URL` attaches to in-memory gateway but is skipped for profile-scoped chats
- profile scopes the entire chat by setting `HERMES_HOME` to the profile dir (same as `hermes -p`)
- workspace_cwd becomes both `HERMES_CWD` and `HERMES_TUI_CWD`
- Uses `_make_tui_argv` from `hermes_cli.main_tui_launch` and `build_subprocess_env` from `tools.environments.local`
- Applies terminal config to env via `apply_terminal_config_to_env`, with profile-scoped handling that drops owned env vars first
- Sets `NODE_ENV=production`, `HERMES_TUI_DISABLE_MOUSE=1`, `HERMES_TUI_INLINE=1`

## Concepts
- chat PTY spawning
- profile scoping
- env propagation
- subprocess environment

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server_chat.py`

_Importance: 5 · Confidence: 1_
