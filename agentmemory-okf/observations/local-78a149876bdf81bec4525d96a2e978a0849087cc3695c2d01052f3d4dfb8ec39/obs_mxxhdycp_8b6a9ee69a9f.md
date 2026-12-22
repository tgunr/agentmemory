---
type: Observation
title: Loaded macos-computer-use skill for background macOS desktop automation
description: Skill view for macOS computer-use automation via the computer_use tool
resource: agentmemory://observation/obs_mxxhdycp_8b6a9ee69a9f
tags: ["macOS computer use automation", "GUI desktop automation", "AX tree accessibility index", "screenshot of the model overlay (SOM)", "element-index clicking", "observation"]
timestamp: 2026-12-21T16:20:15.529640+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

The agent loaded the macos-computer-use skill, which documents background GUI automation on macOS using the computer_use tool. The key guidance is to capture with the som mode, interact by element index from the AX tree instead of pixel coordinates, and re-capture after state-changing actions. This matters because it defines the reliable workflow for driving desktop apps without disturbing the user.

## Facts
- Skill name is macos-computer-use, version 1.0.0, platforms [macos], category desktop, tags computer-use, macos, desktop, automation, gui.
- The skill drives the macOS desktop in the background via a computer_use tool; actions do not move the user cursor, steal keyboard focus, or switch Spaces.
- Canonical workflow: capture first with computer_use(action=capture, mode=som, app=...), then click by element index (e.g. element=7) rather than pixel coordinates, then verify by re-capturing or capture_after=True.
- Capture modes: som (default, screenshot with numbered overlays plus AX-tree index), vision (plain screenshot), ax (AX tree only, no image).
- Actions include capture, click, double_click, right_click, middle_click, drag, scroll, type, key, wait, list_apps, focus_app (raise_window=false default).
- Related skill: browser. Works with any tool-capable model (Claude, GPT, Gemini, open models via OpenAI-compatible endpoints), not just Anthropic.

## Concepts
- macOS computer use automation
- GUI desktop automation
- AX tree accessibility index
- screenshot of the model overlay (SOM)
- element-index clicking

_Importance: 4 · Confidence: 1_
