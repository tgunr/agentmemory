---
type: FileRead
title: TUI gateway terminal.cwd profile resolution
description: Read of server.py lines 2396-2478 covering cwd helpers
resource: agentmemory://observation/obs_mtk2rhf4_26fd25a965dd
tags: ["terminal.cwd workspace resolution", "TUI gateway profile configuration", "config.yaml env expansion", "issue #40334", "fileread"]
timestamp: 2026-09-02T12:31:02.891322+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 3
confidence: 1
---
# Summary

A read of tui_gateway/server.py revealed helpers that resolve terminal.cwd for TUI gateway sessions. They distinguish launch and non-launch profiles and reject placeholder or invalid paths, using profile config to fix stale TERMINAL_CWD behavior described in issue #40334. This matters so fresh and resumed chats start in the intended workspace rather than the process cwd.

## Facts
- _CWD_PLACEHOLDERS contains ".", "auto", and "cwd"; placeholder terminal.cwd values must not be treated as an explicit workspace.
- _configured_cwd_from_cfg(cfg) returns an absolute existing directory for terminal.cwd, or None for placeholders, missing values, non-dict configs, or paths that are not real directories.
- _profile_configured_cwd(profile_home) reads a non-launch profile's config.yaml directly with read_user_config_raw, applies _apply_managed and _expand_env_vars, then resolves terminal.cwd; it fails open and returns None on any exception.
- Issue #40334: in desktop app-global remote mode all profiles share one backend, so process-global TERMINAL_CWD belongs to the launch profile; a session bound to another profile must use that profile's config instead of the stale env var.
- _launch_configured_cwd() resolves the launch profile terminal.cwd from _load_cfg because the dashboard /chat in-memory TUI gateway lacks the bridged TERMINAL_CWD env var that the Node PTY child receives, so reading env alone could leave new chats in os.getcwd().
- _default_session_cwd() returns _launch_configured_cwd() or os.getenv("TERMINAL_CWD") or os.getcwd(), mirroring _completion_cwd so fresh and resumed sessions use the configured terminal.cwd when no bridged TERMINAL_CWD exists.

## Concepts
- terminal.cwd workspace resolution
- TUI gateway profile configuration
- config.yaml env expansion
- issue #40334

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 3 · Confidence: 1_
