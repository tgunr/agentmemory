---
type: Search
title: Grep for chat mode, submissionCore, prompt.submit in ui-tui/src
description: Located TUI submission and mode-related code paths
resource: agentmemory://observation/obs_mufdm8yp_6a05cfa3a7d2
tags: ["prompt.submit RPC", "TUI submission pipeline", "dashboard TUI mode", "busy modes", "search"]
timestamp: 2026-09-24T10:15:45.883879+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Search across ui-tui/src for chat mode, submissionCore, and prompt.submit references surfaced the main TUI submission pipeline and mode handling. The submit path flows through useSubmission into submissionCore, which calls the backend prompt.submit RPC, while mode handling lives in useInputHandlers, useConfigSync, and createGatewayEventHandler.

## Facts
- app.tsx imports useMainApp from ./app/useMainApp.js and destructures appActions, appComposer, appProgress, appStatus, appTranscript, gateway
- useSubmission.ts imports submitPrompt from ./submissionCore.js
- submissionCore.ts issues RPC request 'prompt.submit' with session_id (liveSid) and text (submitText)
- useInputHandlers.ts exports shouldAllowIdleHotkeyExit gated by DASHBOARD_TUI_MODE
- useConfigSync.ts references BUSY_MODES and TUI_BUSY_DEFAULT
- createGatewayEventHandler.ts applies persisted mode pin display.tui_theme (light/dark)

## Concepts
- prompt.submit RPC
- TUI submission pipeline
- dashboard TUI mode
- busy modes

## Files
- `ui-tui/src/app.tsx`
- `ui-tui/src/app/useMainApp.ts`
- `ui-tui/src/app/useSubmission.ts`
- `ui-tui/src/app/submissionCore.ts`
- `ui-tui/src/app/useInputHandlers.ts`
- `ui-tui/src/app/useConfigSync.ts`
- `ui-tui/src/app/createGatewayEventHandler.ts`

_Importance: 4 · Confidence: 1_
