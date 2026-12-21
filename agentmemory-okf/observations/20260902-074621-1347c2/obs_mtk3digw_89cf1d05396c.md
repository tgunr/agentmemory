---
type: FileRead
title: Viewed utils.ts import block at HEAD
description: apps/desktop/src/app/session/hooks/use-session-actions/utils.ts lines 1-40
resource: agentmemory://observation/obs_mtk3digw_89cf1d05396c
tags: ["session-actions hook utilities", "TypeScript barrel re-export", "Git HEAD file inspection", "fileread"]
timestamp: 2026-09-02T12:48:10.683785+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 3
confidence: 1
---
# Summary

Inspected lines 1-40 of utils.ts at HEAD to review its import block and the start of the withAppendedText helper. The module acts as a utility barrel for session-actions hooks, pulling heavily from store state/actions and re-exporting sessionMatchesStoredId for call sites.

## Facts
- File path: apps/desktop/src/app/session/hooks/use-session-actions/utils.ts
- Viewed at HEAD commit via git show in /Users/davec/.hermes/hermes-agent
- Imports from @/store/session include setSessions, setCurrentCwd, setCurrentModel, setCurrentProvider, setCurrentPersonality, setCurrentReasoningEffort, setCurrentServiceTier, setCurrentUsage, setCurrentFastMode, setCurrentBranch, setRememberedSessionId, setYoloActive, $currentCwd, $sessions, getRememberedSessionId, rememberedSessionProfile, sessionMatchesStoredId
- Also imports from @/store/profile, @/store/approval-mode, @/store/onboarding, @/store/updates, @/lib/chat-messages, @/lib/chat-runtime, @/lib/embedded-images, @/components/assistant-ui/reference-kinds, @/hermes, @/app/session/hooks/use-prompt-actions/utils, @/types/hermes
- Re-exports sessionMatchesStoredId for session-actions/tile call sites; canonical definition lives in @/store/session
- withAppendedText(message: ChatMessage, suffix: string): ChatMessage function begins at line 40

## Concepts
- session-actions hook utilities
- TypeScript barrel re-export
- Git HEAD file inspection

## Files
- `apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 3 · Confidence: 1_
