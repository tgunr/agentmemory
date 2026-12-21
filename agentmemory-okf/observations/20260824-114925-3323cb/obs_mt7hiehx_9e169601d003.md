---
type: Observation
title: Loaded computer-use skill v2.0.0 for background desktop automation
description: Skill view returned instructions for driving the user's GUI via the computer_use tool without moving the cursor or stealing focus
resource: agentmemory://observation/obs_mt7hiehx_9e169601d003
tags: ["computer-use automation", "background GUI control", "cua-driver", "accessibility tree / AX tree indexing", "screenshot element grounding (set-of-marks)", "Hermes agent skills", "observation"]
timestamp: 2026-08-24T17:02:53.154645+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 2
confidence: 1
---
# Summary

The agent loaded the computer-use skill to learn how to operate the user's GUI in the background. The skill emphasizes capturing a screenshot with numbered element overlays, then acting by element index rather than raw coordinates, and re-capturing after state changes to verify results. This matters because it defines the safe, non-intrusive automation workflow for desktop tasks while the user keeps working.

## Facts
- Skill name is "computer-use", version 2.0.0, tags: computer-use, desktop, automation, gui, cross-platform; related skill is "browser".
- The computer_use tool drives the desktop in the background (clicking, typing, scrolling, dragging) without moving the user's cursor, stealing keyboard focus, or switching virtual desktops/Spaces; works on macOS, Windows, Linux with any tool-capable model.
- Platform plumbing is handled by cua-driver (github.com/trycua/cua); the Hermes-level computer_use tool exposes a higher-level action vocabulary, not raw cua-driver MCP tools.
- Canonical workflow: capture first (computer_use action="capture" mode="som" app="..."), then click by element index (computer_use action="click" element=N), then verify by re-capturing; capture_after=True can inline the post-action capture.
- Capture modes: som (default, screenshot with numbered element overlays plus AX-tree index), vision (plain screenshot), ax (AX tree only, no image).
- Actions include capture, click, double_click, right_click, middle_click, drag (element/coordinate pairs), scroll (direction and tick amount), and type (output truncated in observation).
- Element indices are far more reliable than pixel coordinates across models; AX role names map to platform accessibility frameworks (AXButton on macOS, Button on Windows UIA, push button on Linux AT-SPI).

## Concepts
- computer-use automation
- background GUI control
- cua-driver
- accessibility tree / AX tree indexing
- screenshot element grounding (set-of-marks)
- Hermes agent skills

_Importance: 2 · Confidence: 1_
