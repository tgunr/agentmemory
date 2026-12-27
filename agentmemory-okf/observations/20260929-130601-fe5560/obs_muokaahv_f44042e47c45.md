---
type: FileRead
title: Read prompt submit logic in submit.ts
description: Lines 880-975 of use-prompt-actions/submit.ts via sed
resource: agentmemory://observation/obs_muokaahv_f44042e47c45
tags: ["session drift recovery", "TypeScript", "prompt submit", "error retry", "session resume", "fileread"]
timestamp: 2026-09-30T20:32:20.895535+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The agent read lines 880-975 of submit.ts to inspect how prompt submissions are built and sent. The code reveals a resilient submit flow that recovers drifted session IDs after sleep/wake, retries session-not-found errors via withSessionNotFoundResume, and handles starved backend loops (#55578 symptom d). Submit params support hidden off-screen widgets, HUD surface mode, voice context delegation, and queued message flags.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/submit.ts
- Lines 880-975 inspected, showing submitParams builder and requestGateway call
- submitParams includes conditional fields: display_kind hidden, surface hud, voice_context, queued, title_preview
- Submit uses withSessionNotFoundResume and withSessionBusyRetry to recover stored session IDs after sleep/wake
- References bug #55578 symptom d for starved backend loop rejecting submits
- updateSessionState publishes stored-to-runtime session ownership before retry

## Concepts
- session drift recovery
- TypeScript
- prompt submit
- error retry
- session resume

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/submit.ts`

_Importance: 5 · Confidence: 1_
