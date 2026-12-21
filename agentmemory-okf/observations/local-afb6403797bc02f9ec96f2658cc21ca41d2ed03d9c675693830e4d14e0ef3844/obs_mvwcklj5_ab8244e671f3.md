---
type: FileRead
title: Read session slash command implementations
description: Lines 290+ of session.ts showing compress, branch, and voice commands
resource: agentmemory://observation/obs_mvwcklj5_ab8244e671f3
tags: ["slash commands", "session management", "RPC gateway", "transcript updates", "TypeScript", "fileread"]
timestamp: 2026-10-31T11:58:16.574899+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 4
confidence: 1
---
# Summary

Read a portion of the session slash command file revealing the compress, branch, and voice command implementations. These commands communicate via RPC to a session gateway, handle canonical vs non-canonical gateway modes, and update the transcript/UI state based on responses. The output was truncated mid-voice command.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/session.ts
- Read offset: 290, limit: 115 lines
- Compress command sends session.compress RPC with session_id and optional focus_topic
- Compress response handler updates transcript, UI state info/usage, and displays summary headlines
- Branch command sends session.branch RPC, resumes session by returned session_id
- Voice command normalizes arg to on/off/tts/status, defaulting to status
- All commands check ctx.gateway.gw.isCanonical to delegate to canonical session control
- Responses use ctx.guarded for typed handling and ctx.guardedErr for errors

## Concepts
- slash commands
- session management
- RPC gateway
- transcript updates
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/session.ts`

_Importance: 4 · Confidence: 1_
