---
type: Search
title: Search for HERMES env vars across desktop/web server code
description: Grep across hermes_cli Python files for HERMES_SESSION_PLATFORM, HERMES_DESKTOP, HERMES_TUI references
resource: agentmemory://observation/obs_mufcyi02_2ba6a787d922
tags: ["environment variables", "desktop launcher", "TUI session spawning", "web server backend", "search"]
timestamp: 2026-09-24T09:57:17.852996+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

A grep across the Hermes desktop/web server codebase enumerated all environment-variable integration points. The results map how the desktop launcher propagates configuration (HERMES_DESKTOP_*) and how the web server/TUI layers consume them, with no references to HERMES_SESSION_PLATFORM in those files.

## Facts
- web_server_chat.py uses HERMES_TUI_* env vars (CWD, DISABLE_MOUSE, INLINE, DASHBOARD, RESUME, SIDECAR_URL, ACTIVE_SESSION_FILE, GATEWAY_URL) to configure spawned TUI sessions
- web_server_lifecycle.py publishes port via HERMES_DESKTOP_READY_FILE
- web_server.py checks HERMES_DESKTOP==1 in multiple places for cron jobs, backend behavior, and credential handling
- main_desktop.py sets many HERMES_DESKTOP_* env vars (BOOT_FAKE, IGNORE_EXISTING, HERMES_ROOT, CWD, DISABLE_GPU, PASSWORD_STORE) when launching
- HERMES_SESSION_PLATFORM had no matches in the searched files

## Concepts
- environment variables
- desktop launcher
- TUI session spawning
- web server backend

## Files
- `hermes_cli/web_server_chat.py`
- `hermes_cli/web_server_lifecycle.py`
- `hermes_cli/web_server.py`
- `hermes_cli/main_desktop.py`

_Importance: 4 · Confidence: 1_
