---
type: conversation
title: Project widget session behavior decisions clarified
description: User answered two clarify questions about status-bar project switching
resource: agentmemory://observation/obs_mun4brhn_47353dcea0ef
tags: ["project widget", "session management", "status bar", "UX decision", "conversation"]
timestamp: 2026-09-29T20:17:49.537919+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 6
confidence: 1
---
# Summary

A clarify tool interaction captured user preferences for project-switching UX: selecting a different project should open a new session rooted at that project rather than re-homing the current one, and the project widget should appear in the status bar popup whenever enabled, matching sibling switchers rather than being sidebar-gated.

## Facts
- When picking a different project from the status-bar widget, user wants: Open a NEW session anchored at that project's root (current chats untouched) — matches ⌘K "go to project" and sidebar behavior
- Project widget visibility: should be visible if enabled in status bar, popping up the same as the other status-bar popup items (not gated solely to when sessions sidebar is open)
- Three session switch choices were offered: new session anchored at root, switch sidebar scope only, or move current session into project

## Concepts
- project widget
- session management
- status bar
- UX decision

_Importance: 6 · Confidence: 1_
