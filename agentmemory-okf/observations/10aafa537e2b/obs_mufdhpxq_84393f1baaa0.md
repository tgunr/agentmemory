---
type: CommandRun
title: HERMES_SESSION_PLATFORM usage across CLI, gateway, and TUI
description: Recursive grep excluding tests found environment-variable references in CLI, gateway, and platform code.
resource: agentmemory://observation/obs_mufdhpxq_84393f1baaa0
tags: ["HERMES_SESSION_PLATFORM", "environment variable propagation", "session context", "gateway platform handling", "commandrun"]
timestamp: 2026-09-24T10:12:14.601003+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

A recursive grep located multiple consumers of HERMES_SESSION_PLATFORM. The variable appears in CLI command handling, shell behavior, and gateway session/platform logic, indicating it is used to identify session platform context and enable platform-specific behavior.

## Facts
- Search ran in ~/.hermes/hermes-agent, recursively for *.py files under hermes_cli/, gateway/, and tui_gateway/, excluding tests, and returned matches with exit code 0.
- hermes_cli/config.py:200 lists HERMES_SESSION_PLATFORM alongside HERMES_SESSION_KEY.
- hermes_cli/blueprint_cmd.py:32 reads HERMES_SESSION_PLATFORM through get_session_env.
- hermes_cli/bang_shell.py:55 reads the value with os.getenv and strips whitespace.
- gateway/session_context.py:41 includes HERMES_SESSION_PLATFORM in a list of session environment variables; lines 182 and 194 discuss non-human-chat surfaces and resolve it with os.getenv("HERMES_PLATFORM") or get_session_env.
- gateway/platforms/base.py:203 references setting a contextvar before the post-handler auto-TTS block, and line 4046 describes a logged, never-raised platform-aware path where HERMES_SESSION_PLATFORM is cleared.

## Concepts
- HERMES_SESSION_PLATFORM
- environment variable propagation
- session context
- gateway platform handling

## Files
- `hermes_cli/config.py`
- `hermes_cli/blueprint_cmd.py`
- `hermes_cli/bang_shell.py`
- `gateway/session_context.py`
- `gateway/platforms/base.py`

_Importance: 2 · Confidence: 1_
