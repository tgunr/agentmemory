---
type: FileRead
title: Read use-prompt-actions hook implementation
description: Examining session interaction and command execution logic
resource: agentmemory://observation/obs_mrp37isj_f8bf5d60c32c
tags: ["React hooks", "Slash commands", "Speech-to-Text (STT)", "Session state management", "useCallback", "fileread"]
timestamp: 2026-07-17T15:22:57.374805+00:00
source: agentmemory
session_id: 20260705_063647_f957b4
importance: 4
confidence: 1
---
# Summary

I read a portion of the `use-prompt-actions` hook to understand how user inputs (text and voice) and cancellations are processed within a session. This includes the logic for dispatching slash commands and managing the session state during an interrupted run.

## Facts
- The `submitText` function handles both standard text submission and slash command execution via `executeSlashCommand`.
- Slash commands are triggered if no attachments are present and the text matches `SLASH_COMMAND_RE`.
- The `transcribeVoiceAudio` function handles Speech-to-Text (STT) using `transcribeAudio`.
- The `cancelRun` function handles session interruption, updating session state to clear busy flags, stream IDs, and pending messages.

## Concepts
- React hooks
- Slash commands
- Speech-to-Text (STT)
- Session state management
- useCallback

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/index.ts`

_Importance: 4 · Confidence: 1_
