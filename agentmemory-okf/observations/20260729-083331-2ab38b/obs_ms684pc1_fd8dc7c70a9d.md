---
type: FileRead
title: Read slash command implementations
description: Examining /profile and /project command logic in slash.ts
resource: agentmemory://observation/obs_ms684pc1_fd8dc7c70a9d
tags: ["slash commands", "session management", "profile switching", "project scoping", "fileread"]
timestamp: 2026-07-29T15:12:48.951541+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 4
confidence: 1
---
# Summary

The agent read the implementation of slash commands within the session hooks. This reveals how users interact with profiles and projects via command-line style inputs in the chat interface.

## Facts
- /profile <name> updates the $newChatProfile and triggers startFreshSessionDraft()
- Profile selection is per-session; changing it affects the next new chat or current empty draft
- /project <name> attempts to re-home the active session to a project's CWD
- Project matching checks both explicit projects ($projects) and the project tree ($projectTree)

## Concepts
- slash commands
- session management
- profile switching
- project scoping

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts`

_Importance: 4 · Confidence: 1_
