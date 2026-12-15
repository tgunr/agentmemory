---
type: CommandRun
title: Scrape Hermes Desktop User Guide
description: Extracting UI/UX details about sidebar, sessions, and notifications
resource: agentmemory://observation/obs_mt5j5hxc_9b4a5470848c
tags: ["UI/UX design patterns", "Git worktrees", "sidebar navigation", "keyboard shortcuts", "session management", "commandrun"]
timestamp: 2026-08-23T08:13:17.944080+00:00
source: agentmemory
session_id: 20260823_031146_0af93d
importance: 3
confidence: 1
---
# Summary

The agent executed a curl command to scrape and parse the Hermes Desktop user guide documentation. This was done to understand the UI layout, sidebar functionality, session management, and keybindings.

## Facts
- Desktop app uses a chat-first window with a left sidebar for navigation and a right sidebar for terminal/file browser.
- Sidebar keyboard shortcuts: Cmd/Ctrl+B toggles left sidebar, Cmd/Ctrl+J toggles right sidebar.
- The roster (Sessions | Bots tab strip) lives in the left sidebar.
- Git worktrees can be created via Cmd/Ctrl+Shift+B to allow parallel agent work.
- Hidden bots are indicated by an eye toggle in the Bots header, which shows a dot for unread activity.
- Group chats feature a "needs you" badge in the roster.

## Concepts
- UI/UX design patterns
- Git worktrees
- sidebar navigation
- keyboard shortcuts
- session management

## Files
- `https://hermes-agent.nousresearch.com/docs/user-guide/desktop`

_Importance: 3 · Confidence: 1_
