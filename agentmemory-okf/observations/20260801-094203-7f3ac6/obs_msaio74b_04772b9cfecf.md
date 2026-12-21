---
type: Search
title: Searched terminal/cwd/tab related files in desktop app
description: post_tool_call hook after search_files for terminal open/cwd/spawn patterns
resource: agentmemory://observation/obs_msaio74b_04772b9cfecf
tags: ["terminal session management", "current working directory (cwd)", "terminal tabs", "pty/spawn", "keybindings", "search"]
timestamp: 2026-08-01T15:18:59.327424+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 5
confidence: 1
---
# Summary

A file search was run across the Hermes desktop app to locate code dealing with terminal opening, current working directory (cwd) handling, terminal tabs, pty/spawn cwd, and tab-cwd interactions. The search returned 28 files, with the most relevant concentrated in src/app/right-sidebar/terminal/ and src/lib/keybinds/. This discovery step maps where terminal session lifecycle and cwd logic lives before any potential edits.

## Facts
- Search path: /Users/davec/.hermes/hermes-agent/apps/desktop
- Pattern: terminal.*open|open.*terminal|terminal_tab|cwd.*terminal|terminal.*cwd|pty.*cwd|spawn.*cwd|tab.*cwd
- Total matching files: 28
- Key terminal module files: terminals.ts, use-terminal-session.ts, agent-terminal-stream.ts, persistent.tsx, rail.test.tsx, terminals.test.ts
- Key keybinding files: lib/keybinds/actions.ts, lib/keybinds/composer-focus-keys.ts
- Other matches span i18n, store, session hooks, electron, settings, and chat composer areas

## Concepts
- terminal session management
- current working directory (cwd)
- terminal tabs
- pty/spawn
- keybindings

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/right-sidebar/terminal/terminals.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/right-sidebar/terminal/use-terminal-session.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/right-sidebar/terminal/agent-terminal-stream.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/right-sidebar/terminal/persistent.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/right-sidebar/terminal/rail.test.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/right-sidebar/terminal/terminals.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/keybinds/actions.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/keybinds/composer-focus-keys.ts`

_Importance: 5 · Confidence: 1_
