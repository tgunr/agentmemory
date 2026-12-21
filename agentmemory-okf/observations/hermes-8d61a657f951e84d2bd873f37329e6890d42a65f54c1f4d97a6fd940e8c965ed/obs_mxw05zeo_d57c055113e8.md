---
type: conversation
title: How to change working directory via composer Workspace picker
description: User asked how to move into a project and change the working directory; answer located the Workspace picker in the composer and queued the move for the current chat.
resource: agentmemory://observation/obs_mxw05zeo_d57c055113e8
tags: ["Workspace picker", "composer session controls", "working directory switching", "project anchoring / move chat to project", "sidebar grouping", "command palette ⌘K", "conversation"]
timestamp: 2026-12-20T15:30:24Z
source: agentmemory
session_id: hermes-8d61a657f951e84d2bd873f37329e6890d42a65f54c1f4d97a6fd940e8c965ed
importance: 2
confidence: 1
---
# Summary

The user could not find a way to change the working directory or move into a project. The answer explained that the control is the Workspace picker inside the composer's Session controls sheet, plus several alternative move/enter-project actions, and noted that the switch for the current chat was already queued to apply at the end of the turn. This matters because it clarifies UI navigation and the timing of working-directory changes mid-session.

## Facts
- The cwd/project switcher is not in the sidebar; it is the Workspace picker in the composer. In the compact layout the project pill sits one level down: bottom-right of the chat input, click the summary chip showing "Efficient · Med ▾" (the "Session controls" button).
- In the Session controls sheet, the Workspace row shows the current project or 🏠 Home; clicking it and choosing Freefall sets this chat's working directory to /Users/davec/Work/freefall and makes Freefall the active project.
- The same dropdown offers "Change working directory…" (native folder picker for any path), "New project", and rename/add-folder for the active project.
- Alternative ways to enter a project: right-click a chat row → Move to project → Freefall (refuses mid-turn with "Stop the running turn, then move the chat"); dragging a chat row onto the project row does the same; sidebar project row → "New session in Freefall" opens a fresh chat anchored at the project root; project row ⋯ → "Set active" marks Freefall active; ⌘K palette → "go to project" jumps into the project.
- Sidebar grouping is set to "status", which hides the Projects tree; switching grouping to "Project" surfaces project rows and their "New session in…" buttons. In this profile the only project is Freefall, so the picker is short.
- The equivalent switch was already queued for this chat: it will move to /Users/davec/Work/freefall when the turn ends, while commands in the current turn still run in the old folder. After the turn the status bar chip currently reading "Home Directory" should show the Freefall project name.

## Concepts
- Workspace picker
- composer session controls
- working directory switching
- project anchoring / move chat to project
- sidebar grouping
- command palette ⌘K

## Files
- `/Users/davec/Work/freefall`

_Importance: 2 · Confidence: 1_
