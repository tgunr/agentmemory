---
type: CommandRun
title: Hermes app UI captured via computer_use SOM mode
description: computer_use tool captured screen object model of Hermes application
resource: agentmemory://observation/obs_mtda6v8f_e2fb66f7dc5f
tags: ["computer_use", "SOM (Screen Object Model)", "UI automation", "Hermes app", "gateway switching", "commandrun"]
timestamp: 2026-08-28T18:24:34.715939+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A computer_use capture action was executed against the Hermes app in SOM (Screen Object Model) mode, returning a detailed accessibility tree of the UI. The capture reveals a multi-panel interface with session management, gateway selection ("This device"), and an active session "Mini.local hy3:free" showing 142 messages and 75 tool calls. This documents the current UI state for potential automation or debugging context.

## Facts
- Tool: computer_use with action=capture, app=Hermes, mode=som
- Screen dimensions: 1456x1137, window title: Hermes
- Registered gateway dropdown shows: "This device"
- Session visible: "Mini.local hy3:free · 142 messages · 75 tool calls"
- Tab group contains: SESSIONS, BOTS, FILES Close, TERMINAL Close
- Sidebar buttons include: Hide sidebar (6 unread sessions), Swap sidebar sides, Layout editor, HUD mode, Mute haptics, Open settings, Hide right sidebar
- Session list buttons: New session, Capabilities, Messaging, Artifacts, Scheduled jobs, Kanban
- Search field present: "Search sessions"
- Pinned sessions section with hint: "Shift-click a chat to pin"
- Default sessions section with options: Switch to default, Hide default sessions, New session in default

## Concepts
- computer_use
- SOM (Screen Object Model)
- UI automation
- Hermes app
- gateway switching

## Files
- `Hermes`

_Importance: 4 · Confidence: 1_
