---
type: Observation
title: Loaded macos-computer-use skill for background macOS desktop control
description: Skill documentation defining the computer_use tool workflow for driving the Mac GUI without disturbing the user
resource: agentmemory://observation/obs_mv2oldiq_8cded2d4f423
tags: ["computer_use tool", "macOS GUI automation", "accessibility tree (AX) indexing", "screenshot-based mouse control", "background desktop control", "headless computer use", "observation"]
timestamp: 2026-10-10T17:41:42.959295+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

The agent loaded the macos-computer-use skill, which documents using the computer_use tool to control the macOS desktop in the background via screenshots and accessibility-tree element indexing. The guidance emphasizes capturing before acting, clicking by element index, and verifying state changes with follow-up captures while never raising windows or disturbing the user. This matters for any GUI automation task because it defines the reliable interaction pattern and safety constraints.

## Facts
- The computer_use tool drives the macOS desktop in the background and does not move the user's cursor, steal keyboard focus, or switch Spaces.
- Canonical workflow: capture first with computer_use(action="capture", mode="som", app="Safari"), then click by element index (computer_use(action="click", element=7)) rather than pixel coordinates, which is more reliable across models.
- Capture modes: som returns screenshot plus numbered overlays and AX-tree index (default), vision returns a plain screenshot, ax returns the AX tree only with no image.
- Actions include capture, click, double_click, right_click, middle_click, drag, scroll, type, key, wait, list_apps, and focus_app; all accept optional capture_after=True and element targets accept modifiers like cmd or shift.
- Background rules: never use raise_window=True unless the user explicitly asked for a window in front, and scope captures to an app to avoid leaking other open windows.
- The skill works with any tool-capable model, not just Anthropic models, and is related to the browser skill.

## Concepts
- computer_use tool
- macOS GUI automation
- accessibility tree (AX) indexing
- screenshot-based mouse control
- background desktop control
- headless computer use

_Importance: 5 · Confidence: 1_
