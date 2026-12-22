---
type: Observation
title: Loaded macos-computer-use skill for background macOS desktop automation
description: Skill view returned the full instructions for using the computer_use tool on macOS
resource: agentmemory://observation/obs_mt7h5rjs_7d9ccd18b9e8
tags: ["computer_use tool", "macOS desktop automation", "accessibility (AX) tree indexing", "screenshot-based GUI automation (set-of-marks)", "background input routing", "observation"]
timestamp: 2026-08-24T16:53:03.468610+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 3
confidence: 1
---
# Summary

The agent loaded the macos-computer-use skill to learn how to drive the macOS desktop via the computer_use tool. The skill establishes a capture-then-click-by-element-index-verify workflow so GUI automation can run in the background without disrupting the user. This matters because reliable element-index targeting and scoped app captures are the core practices for safe, non-intrusive desktop control.

## Facts
- Skill name is macos-computer-use, version 1.0.0, platform macos, category desktop, tags include computer-use, macos, desktop, automation, gui; related skill is browser.
- The computer_use tool drives the Mac in the background and does not move the user's cursor, steal keyboard focus, or switch Spaces; it works with any tool-capable model (Claude, GPT, Gemini, local OpenAI-compatible endpoints).
- Canonical workflow: capture first with computer_use(action="capture", mode="som", app="Safari") returning screenshot with numbered overlays plus AX-tree index (e.g. #1 AXButton 'Back' @ (12, 80, 28, 28) [Safari]); then click by element index (element=7) rather than pixel coordinates; then verify by re-capturing, optionally inline via capture_after=True on the same call.
- Capture modes: som (default) = screenshot plus numbered overlays and AX index for vision models; vision = plain screenshot; ax = AX tree only with no image for text-only models.
- Available actions: capture, click, double_click, right_click, middle_click, drag, scroll (direction/amount in ticks), type, key (e.g. cmd+s, return, escape, ctrl+alt+t), wait (seconds), list_apps, focus_app (raise_window=false by default). All actions accept optional capture_after=True; element-targeting actions accept modifiers=["cmd","shift"].
- Background rules: never pass raise_window=True unless the user explicitly asked to bring a window to front; scope captures to a specific app to reduce noise and avoid leaking other windows; do not switch Spaces.

## Concepts
- computer_use tool
- macOS desktop automation
- accessibility (AX) tree indexing
- screenshot-based GUI automation (set-of-marks)
- background input routing

_Importance: 3 · Confidence: 1_
