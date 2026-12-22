---
type: CommandRun
title: Viewed macos-computer-use skill definition
description: skill_view returned metadata and full usage guide for background macOS desktop automation
resource: agentmemory://observation/obs_mxxrshe6_193ded139b0b
tags: ["macOS desktop automation", "computer_use tool", "accessibility tree (AX tree)", "screen capture with numbered overlays (SOM)", "background GUI automation", "commandrun"]
timestamp: 2026-12-21T21:11:29.550623+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 4
confidence: 1
---
# Summary

The agent invoked skill_view to inspect the macos-computer-use skill, which provides background macOS GUI automation via a computer_use tool. The skill enables screenshot capture with accessibility-tree element indexing, clicking by element index rather than pixel coordinates, and cross-app automation without disrupting the user's active workspace. This matters because it establishes the pattern for future desktop automation tasks on macOS.

## Facts
- Tool: skill_view with name "macos-computer-use", duration 98ms, status ok
- Skill version 1.0.0, platforms: [macos], category: desktop
- Tags: computer-use, macos, desktop, automation, gui; related skill: browser
- Description: Drives macOS desktop in background without moving cursor, stealing focus, or switching Spaces
- Works with any tool-capable model (Claude, GPT, Gemini, local OpenAI-compatible endpoints)
- Capture modes: som (default, screenshot + numbered overlays + AX index), vision (plain screenshot), ax (AX tree only)
- Actions: capture, click, double_click, right_click, middle_click, drag, scroll, type, key, wait, list_apps, focus_app
- Canonical workflow: capture with element index, click by element=N, verify with capture_after=True

## Concepts
- macOS desktop automation
- computer_use tool
- accessibility tree (AX tree)
- screen capture with numbered overlays (SOM)
- background GUI automation

## Files
- `skill: macos-computer-use`

_Importance: 4 · Confidence: 1_
