---
type: FileRead
title: Read slash command handler module
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts
resource: agentmemory://observation/obs_mrxf8y2o_a386e04a05d9
tags: ["React hooks", "slash command dispatcher", "dependency injection", "session management", "fileread"]
timestamp: 2026-07-23T11:22:08.633961+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 4
confidence: 1
---
# Summary

Read the slash.ts module which encapsulates slash command dispatching logic into a dedicated React hook with explicit dependency injection. The file reveals how the desktop app handles slash commands, session creation/resumption, and integration with various Zustand-like stores. Understanding this is key to modifying slash command behavior or adding new slash handlers.

## Facts
- File exports useSlashCommand hook extracted from usePromptActions
- Hook accepts SlashCommandDeps dependency object with session, gateway, and UI callbacks
- Defines SlashActionCtx interface for slash invocation context
- Uses React useCallback to memoize the slash command dispatcher
- Imports from desktop-slash-commands, session store, profile store, projects store, and chat-runtime

## Concepts
- React hooks
- slash command dispatcher
- dependency injection
- session management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts`

_Importance: 4 · Confidence: 1_
