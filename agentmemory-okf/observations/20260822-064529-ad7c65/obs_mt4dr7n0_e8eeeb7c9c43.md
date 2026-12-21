---
type: CommandRun
title: Read slash command dispatch logic in gateway/run.py
description: Lines 17420-17470 of gateway/run.py in hermes-agent
resource: agentmemory://observation/obs_mt4dr7n0_e8eeeb7c9c43
tags: ["slash command dispatch", "alias expansion", "access control", "pre-command observer hook", "gateway/run.py", "commandrun"]
timestamp: 2026-08-22T12:54:27.175408+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 4
confidence: 1
---
# Summary

Read lines 17420-17470 of gateway/run.py revealing the slash command dispatch pipeline: alias expansion from quick_commands config, per-platform access control gating, and the v1 observer-only pre-command hook fired before core command handling. The code documents deliberate architectural decisions about hook placement and control-plane exclusions for live agent operations.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/gateway/run.py, lines 17420-17470
- Alias quick commands are expanded before built-in dispatch when _cmd_def is None and the command exists in config.quick_commands with type "alias"
- Alias targets are normalized to start with "/", user args are appended, and _cmd_def is re-resolved against the canonical command
- Per-platform slash command access control checks allow_admin_from for source scope; when set, non-admins can only run user_allowed_commands plus always-allowed floor (/help, /whoami)
- Plain chat is unaffected; only slash commands are gated by access control
- Pre-command observer hook (#64204) fires via hermes_cli.plugins.fire_pre_command_hook with surface="gateway" for every recognized slash command before core handling
- The hook is observer-only in v1 (return value ignored); running-agent intercept path (/stop, /approve) deliberately does NOT fire this hook
- Placement matters: cold-path dispatch only reached when no agent is running for the session

## Concepts
- slash command dispatch
- alias expansion
- access control
- pre-command observer hook
- gateway/run.py

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 4 · Confidence: 1_
