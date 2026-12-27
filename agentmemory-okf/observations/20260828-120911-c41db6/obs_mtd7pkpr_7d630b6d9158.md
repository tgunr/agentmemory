---
type: discovery
title: Viewed macos-computer-use skill definition
description: skill_view returned metadata and markdown content for macOS background automation
resource: agentmemory://observation/obs_mtd7pkpr_7d630b6d9158
tags: ["computer_use tool", "macOS desktop automation", "background GUI automation", "SOM capture mode", "Accessibility tree (AX-tree)", "discovery"]
timestamp: 2026-08-28T17:15:08.700632+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

The agent invoked skill_view to inspect the macos-computer-use skill, receiving its metadata and full markdown documentation. The skill defines a universal background macOS automation protocol using the computer_use tool, emphasizing element-indexed interaction over pixel coordinates and non-intrusive input routing that preserves the user's active session.

## Facts
- Skill name: macos-computer-use, version 1.0.0, platforms: [macos]
- Tags: computer-use, macos, desktop, automation, gui; related skill: browser
- Description: Drive macOS desktop in background without stealing cursor, keyboard focus, or Space
- Canonical workflow: capture (mode=som) → click by element index → verify with capture_after
- computer_use actions: capture, click, double_click, right_click, middle_click, drag, scroll, type, key, wait, list_apps, focus_app
- Capture modes: som (default, screenshot+AX index), vision (plain screenshot), ax (AX tree only)
- Background rules: never raise_window=True unless requested; scope captures to app; don't switch Spaces

## Concepts
- computer_use tool
- macOS desktop automation
- background GUI automation
- SOM capture mode
- Accessibility tree (AX-tree)

## Files
- `skill: macos-computer-use`

_Importance: 4 · Confidence: 1_
