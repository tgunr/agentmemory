---
type: FileRead
title: Read slash command handler in use-prompt-actions/slash.ts
description: Lines 300-369+ of /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts
resource: agentmemory://observation/obs_mt4ij57b_5d8d190cf734
tags: ["slash command dispatch", "session busy queueing", "prefill directive", "goal store seeding", "fileread"]
timestamp: 2026-08-22T15:08:08.850051+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

Read a section of the slash command dispatcher that handles goal seeding, /undo prefill, message validation, display text projection, and busy-session queueing. The code carefully targets the resolved session rather than the foreground chat to prevent kickoff prompts from being sent to the wrong conversation, a bug previously seen with /work in fresh tabs.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts
- Lines 302-304: Seeds goal store from notice when name === 'goal' so indicator shows active goal immediately
- Lines 311-317: /undo prefill directive drops backed-up message into composer via setComposerDraft and returns without submitting
- Lines 331-332: Computes projected display text from dispatch.display or skillInvocationText(message)
- Lines 338-359: When target session is busy, queues prompt via enqueueQueuedPrompt on resolved composer session key instead of losing kickoff; references issue #63352
- Lines 363-369: Warns that bare submitPromptText re-resolves from activeSessionIdRef (foreground chat), causing kickoff messages to leak into wrong conversation

## Concepts
- slash command dispatch
- session busy queueing
- prefill directive
- goal store seeding

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts`

_Importance: 5 · Confidence: 1_
