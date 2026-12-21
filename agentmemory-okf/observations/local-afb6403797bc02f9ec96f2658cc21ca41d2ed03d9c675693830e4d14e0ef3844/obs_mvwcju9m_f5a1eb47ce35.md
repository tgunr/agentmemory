---
type: Search
title: Search for /resume and local command references
description: Searched ui-tui/src for resume, handleLocalCommand, localCommands, case 'clear' pattern
resource: agentmemory://observation/obs_mvwcju9m_f5a1eb47ce35
tags: ["slash commands", "/resume command", "session management", "command handler", "search"]
timestamp: 2026-10-31T11:57:41.239949+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 5
confidence: 1
---
# Summary

A file search across the Hermes UI-TUI source found 21 references to /resume, primarily in slash command handling, user-facing messages, help text, and tests. The /resume command is used to reload cold sessions, with test coverage in createSlashHandler.test.ts confirming it opens the sessions overlay and accepts session identifiers. No results were returned for handleLocalCommand, localCommands, or case 'clear', suggesting those patterns may not exist in this codebase.

## Facts
- 21 total matches found across 12 files
- /resume slash command reopens cold sessions by id or title (session.ts line 236)
- createSlashHandler.test.ts verifies /resume opens sessions overlay and handles /resume sid-old (lines 52-81)
- userMessages.ts i18n contains /resume copy for disconnected sessions (lines 24, 51)
- helpHint.tsx lists /resume as a documented command (line 13)
- No matches were found for handleLocalCommand, localCommands, or case 'clear' in the output
- Other matches appear in subscriptionOverlay.tsx, loopStatus.ts, useMainApp.ts, and branding test

## Concepts
- slash commands
- /resume command
- session management
- command handler

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/session.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createSlashHandler.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/__tests__/createSlashHandler.test.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/i18n/en/userMessages.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/components/helpHint.tsx`

_Importance: 5 · Confidence: 1_
