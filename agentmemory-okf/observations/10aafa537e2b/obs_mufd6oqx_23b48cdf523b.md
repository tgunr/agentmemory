---
type: Search
title: Search for session.create and HERMES_TUI env usage in ui-tui/src
description: grep across TypeScript sources for session creation and env-based TUI configuration
resource: agentmemory://observation/obs_mufd6oqx_23b48cdf523b
tags: ["session creation RPC", "environment configuration", "TUI startup env vars", "theme env pin", "search"]
timestamp: 2026-09-24T10:03:39.841531+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A grep across ui-tui/src located the session.create RPC call site in useSessionLifecycle.ts and enumerated the HERMES_TUI_* environment variables that drive startup resume, query, image, cwd, theme, background, mouse tracking, and destructive-action confirmation. The output was truncated, so additional matches may exist beyond those shown.

## Facts
- ui-tui/src/app/useSessionLifecycle.ts:214 calls rpc<SessionCreateResponse>('session.create', {...})
- ui-tui/src/app/useSessionLifecycle.ts:48 exports writeActiveSessionFile(sessionId, file = process.env.HERMES_TUI_ACTIVE_SESSION_FILE)
- ui-tui/src/config/env.ts:28 exports STARTUP_RESUME_ID = (process.env.HERMES_TUI_RESUME ?? '').trim()
- ui-tui/src/config/env.ts:29 exports STARTUP_QUERY = (process.env.HERMES_TUI_QUERY ?? '').trim()
- ui-tui/src/config/env.ts:30 exports STARTUP_IMAGE = (process.env.HERMES_TUI_IMAGE ?? '').trim()
- ui-tui/src/config/env.ts:33 exports STARTUP_WORKSPACE_CWD = (process.env.HERMES_TUI_CWD ?? '').trim()
- ui-tui/src/config/env.ts:41-44 defines mouse tracking via HERMES_TUI_MOUSE_TRACKING and legacy HERMES_TUI_DISABLE_MOUSE=1
- ui-tui/src/config/env.ts:55 exports NO_CONFIRM_DESTRUCTIVE = truthy(process.env.HERMES_TUI_NO_CONFIRM)
- ui-tui/src/config/env.ts:60 exports DASHBOARD_TUI_MODE
- ui-tui/src/app/createGatewayEventHandler.ts manages HERMES_TUI_THEME, HERMES_TUI_BACKGROUND, HERMES_TUI_LIGHT env pins
- ui-tui/src/app/slash/commands/debug.ts prints HERMES_TUI_BACKGROUND and HERMES_TUI_THEME
- ui-tui/src/app/slash/commands/core.ts references HERMES_TUI_FORCE_OSC52=1 for clipboard fallback

## Concepts
- session creation RPC
- environment configuration
- TUI startup env vars
- theme env pin

## Files
- `ui-tui/src/app/useSessionLifecycle.ts`
- `ui-tui/src/config/env.ts`
- `ui-tui/src/app/createGatewayEventHandler.ts`
- `ui-tui/src/app/slash/commands/debug.ts`
- `ui-tui/src/app/slash/commands/core.ts`

_Importance: 5 · Confidence: 1_
