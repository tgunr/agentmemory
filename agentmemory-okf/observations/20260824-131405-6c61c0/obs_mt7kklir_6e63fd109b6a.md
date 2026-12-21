---
type: discovery
title: Loaded macos-computer-use skill for background desktop automation
description: Skill doc for the computer_use tool: SOM capture, element-index clicking, non-intrusive background actions
resource: agentmemory://observation/obs_mt7kklir_6e63fd109b6a
tags: ["computer_use tool", "macOS desktop automation", "background GUI automation", "accessibility tree (AX tree)", "SOM capture (screenshot with numbered overlays)", "element index clicking", "capture_after verification", "skill loading", "discovery"]
timestamp: 2026-08-24T18:28:34.415702+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 6
confidence: 1
---
# Summary

The agent loaded the macos-computer-use skill documentation, which defines how to operate the macOS desktop in the background via the computer_use tool. Key takeaways are the capture → click-by-element-index → verify workflow, the three capture modes (som, vision, ax), the full action list, and the background rules that forbid raising windows and encourage app-scoped captures. This establishes the conventions the agent should follow whenever computer_use is available.

## Facts
- Skill name: macos-computer-use, version 1.0.0, platform: macos; tags: computer-use, macos, desktop, automation, gui; category: desktop; related_skills: browser
- Purpose: drive the macOS desktop in the background (screenshots, mouse, keyboard, scroll, drag) without stealing the user's cursor, keyboard focus, or Spaces — unlike pyautogui-style automation
- Works with any tool-capable model (Claude, GPT, Gemini, local OpenAI-compatible endpoints); no Anthropic-native schema required
- Canonical workflow: (1) capture with mode=som (screenshot + numbered overlays + AX-tree index), (2) click by element index (e.g. computer_use(action="click", element=7)), (3) verify with capture_after=True
- AX index lines look like: "#1 AXButton 'Back' @ (12, 80, 28, 28) [Safari]"
- Capture modes: som (default; screenshot + overlays + AX index, best for vision models), vision (plain screenshot), ax (AX tree only, no image — for text-only models)
- Actions: capture, click, double_click, right_click, middle_click, drag, scroll, type, key, wait, list_apps, focus_app
- click/double_click/right_click/middle_click accept element=N or coordinate=[x, y]; drag accepts from_element/to_element or from/to_coordinate; scroll uses direction + amount (ticks); key examples: "cmd+s", "return", "escape", "ctrl+alt+t"
- All actions accept optional capture_after=True; element-targeting actions accept modifiers=["cmd","shift"] for held keys
- focus_app defaults to raise_window=false; background rules: never raise_window=True unless explicitly requested, scope captures to an app (app="Safari") to reduce noise and avoid leaking other windows
- Skill content was truncated in the tool output

## Concepts
- computer_use tool
- macOS desktop automation
- background GUI automation
- accessibility tree (AX tree)
- SOM capture (screenshot with numbered overlays)
- element index clicking
- capture_after verification
- skill loading
- 桌面自动化

## Files
- `macos-computer-use`

_Importance: 6 · Confidence: 1_
