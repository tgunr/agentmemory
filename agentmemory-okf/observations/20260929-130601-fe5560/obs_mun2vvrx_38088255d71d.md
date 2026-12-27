---
type: FileRead
title: Read desktop submit.ts prompt-action hook
description: Full contents of use-prompt-actions/submit.ts (truncated at 12k)
resource: agentmemory://observation/obs_mun2vvrx_38088255d71d
tags: ["prompt submission", "session resume single-flight", "composer scope seam", "attachment sync", "voice playback interruption", "fileread"]
timestamp: 2026-09-29T19:37:28.985158+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The file implements the desktop prompt submission flow, wiring together session state, attachment sync, voice playback interruption, and recovery helpers. It exposes a SubmitPromptDeps interface and a scope seam allowing tile composers to submit independently of the main view. Output was truncated at 12000 characters.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/submit.ts
- Defines SubmitPromptDeps interface consumed by the prompt submission hook
- Depends on single-flight resume helpers (registerRecoveredRuntime, singleFlightSessionResume, takeRecoveredRuntime) and utils (acquireSubmitInFlight, withSessionBusyRetry, withSessionNotFoundResume, isSessionBusyError, etc.)
- Handles voice playback interruption via isVoicePlaybackActive/markVoicePlaybackInterrupted/stopVoicePlayback/takeVoicePlaybackInterrupted
- Supports a composer scope seam so session tiles can submit without mutating primary view $busy/$messages or clearing main attachment chips
- Manages attachments via syncAttachmentsForSubmit and composer store ($composerAttachments, revokeDiscardedAttachmentPreviews, terminalContextBlocksFromDraft)
- Uses session stores ($activeSessionId, $sessions, $sessionStates) plus resolveActiveTranscriptSession/profileScopeForTranscriptSession from background-sync hook
- Imports finalizeInterruptedMessages from ./rewind for interrupted message handling

## Concepts
- prompt submission
- session resume single-flight
- composer scope seam
- attachment sync
- voice playback interruption

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/submit.ts`

_Importance: 5 · Confidence: 1_
