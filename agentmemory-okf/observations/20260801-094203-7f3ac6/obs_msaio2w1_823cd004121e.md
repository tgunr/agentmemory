---
type: FileRead
title: Read server.py terminal.cwd resolution functions
description: Lines 1290-1372 of /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
resource: agentmemory://observation/obs_msaio2w1_823cd004121e
tags: ["terminal.cwd resolution", "config bridge", "workspace directory resolution", "profile configuration", "issue #40334", "fileread"]
timestamp: 2026-08-01T15:18:53.794940+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 4
confidence: 1
---
# Summary

Read a section of tui_gateway/server.py containing functions that resolve terminal.cwd for TUI gateway sessions. The code distinguishes launch and non-launch profiles, reads config files directly instead of relying on process environment variables, and falls back to os.getcwd() when no valid configured cwd exists. Issue #40334 is referenced regarding stale env vars for non-launch profile sessions.

## Facts
- _CWD_PLACEHOLDERS = {".", "auto", "cwd"} — values not treated as explicit workspace
- _configured_cwd_from_cfg(cfg) returns None for placeholders, missing values, or paths that don't resolve to a real directory
- _profile_configured_cwd(profile_home) reads a non-launch profile's config.yaml directly to avoid stale TERMINAL_CWD env var (issue #40334)
- _launch_configured_cwd() reads the launch profile's terminal.cwd via _load_cfg() for in-memory TUI gateway sessions
- _default_session_cwd() falls back to launch configured cwd, then TERMINAL_CWD env, then os.getcwd()

## Concepts
- terminal.cwd resolution
- config bridge
- workspace directory resolution
- profile configuration
- issue #40334

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
