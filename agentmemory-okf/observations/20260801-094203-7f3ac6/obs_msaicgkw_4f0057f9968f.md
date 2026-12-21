---
type: Search
title: Shell-related references in hermes cli.py
description: Search for "shell" in /Users/davec/.hermes/hermes-agent/cli.py returned 132 matches (truncated)
resource: agentmemory://observation/obs_msaicgkw_4f0057f9968f
tags: ["terminal shell integration", "prompt_toolkit", "environment variable configuration", "TUI", "shell hooks", "Windows path handling", "terminal buffer drift", "bang command", "search"]
timestamp: 2026-08-01T15:09:51.716982+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 2
confidence: 1
---
# Summary

A broad search for "shell" in the Hermes CLI revealed many terminal- and shell-related behaviors across the file. These include environment loading, terminal env vars, shell-hook registration, TUI input-mode cleanup, Windows path variants, buffer-drift recovery, and local bang commands. The results are truncated and cover distinct subsystems rather than one coherent feature.

## Facts
- Lines 216-218: .env is loaded from ~/.hermes/.env first, then project root as dev fallback; user-managed env files override stale shell exports on restart.
- Lines 688-693 map env vars including TERMINAL_DOCKER_ORPHAN_REAPER, TERMINAL_SANDBOX_DIR, persistent_shell (TERMINAL_PERSISTENT_SHELL), and SUDO_PASSWORD.
- Lines 1046-1052: deferred CLI startup registers shell hooks via agent.shell_hooks.register_from_config; failure is logged at debug level.
- Lines 1350-1352: _reset_terminal_input_modes_on_exit disables focus reporting and mouse tracking on TUI exit so they do not leak into the next shell session.
- Lines 1408-1411: native Windows uses forward-slash paths like C:/Users/... which bash and Python handle, while Git Bash, MSYS2, and WSL-mounted repos may surface /c/... or /cygdrive/c/... variants.
- Lines 4813-4817: terminal buffer drift recovery handles external redraws from macOS cmux/tmux tab switches, clear from a subshell, and SSH window restores that repaint without SIGWINCH, desyncing prompt_toolkit's tracked _cursor_pos.
- Lines 5405-5408: TUI width can be narrower than shutil.get_terminal_size() on Termux/mobile shells, so prompt_toolkit width should be preferred while an app is active.
- Lines 7030-7038: a bang shell command is checked before slash dispatch, matching the Enter path so an editor-saved bang command runs locally instead of being sent to the agent.

## Concepts
- terminal shell integration
- prompt_toolkit
- environment variable configuration
- TUI
- shell hooks
- Windows path handling
- terminal buffer drift
- bang command

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 2 · Confidence: 1_
