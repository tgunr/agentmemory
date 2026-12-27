---
type: CommandRun
title: Explored Hermes browser session and supervisor code
description: Ran grep commands on ~/.hermes/hermes-agent browser module and browser_vault_tool.py
resource: agentmemory://observation/obs_mxyp4lgt_1b375dd0477c
tags: ["browser session management", "Chromium user data dir", "CDP endpoint", "supervisor attachment", "gestion de sesiones del navegador", "commandrun"]
timestamp: 2026-12-22T12:44:42.029799+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

Executed a Python snippet via hermes_tools.terminal to grep the Hermes agent codebase for browser session management logic. Discovered session_for_task, _bot_desktop_target, _launch_target, _create_chromium_session in session.py, and _ensure_supervisor in browser_vault_tool.py. This reveals how the agent manages shared Chromium profiles, task-scoped sessions, and supervisor attachment via CDP.

## Facts
- session_for_task() at ~/.hermes/hermes-agent/browser/session.py:163 returns active session for task_id or finds session by owner_task_id, excluding local sidecar keys
- _bot_desktop_target() returns shared Bot Desktop profile (launcher key + launch kwargs) when DISPLAY is published, reusing human-started Chromium instance
- _launch_target() prefers Bot Desktop shared profile, falls back to browser.session_cloud.user_data_dir(), then ephemeral cache_key
- _create_chromium_session() imports from bots.desktop placement and runtime
- _ensure_supervisor() at ~/.hermes/hermes-agent/tools/browser_vault_tool.py:247 attaches supervisor to task's session CDP endpoint on demand, browser_exec attaches one on every call
- Command duration was 6229ms, status ok, no errors

## Concepts
- browser session management
- Chromium user data dir
- CDP endpoint
- supervisor attachment
- gestion de sesiones del navegador

## Files
- `~/.hermes/hermes-agent/browser/session.py`
- `~/.hermes/hermes-agent/tools/browser_vault_tool.py`

_Importance: 5 · Confidence: 1_
