---
type: Observation
title: Loaded computer-use skill v2.0.0 for background desktop automation
description: Skill retrieval describing the computer_use tool for driving the user's desktop without disturbing focus or cursor
resource: agentmemory://observation/obs_mt7h5rjs_52bbf9aa16bf
tags: ["computer-use automation", "GUI automation", "accessibility tree (AX)", "background desktop control", "cua-driver", "element indexing", "observation"]
timestamp: 2026-08-24T16:53:03.485385+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 3
confidence: 1
---
# Summary

The agent loaded the computer-use skill to learn how to drive the user's desktop in the background through a computer_use tool. The skill teaches a capture-then-act loop using numbered accessibility-element indices instead of coordinates, with optional post-action verification. This knowledge applies to future GUI automation tasks on macOS, Windows, or Linux.

## Facts
- computer-use skill version 2.0.0; the computer_use tool drives the user's desktop in the background, without moving the cursor, stealing keyboard focus, or switching virtual desktops/Spaces (unlike pyautogui-style automation).
- Cross-platform for macOS, Windows, and Linux; works with any tool-capable model (Claude, GPT, Gemini, or local OpenAI-compatible endpoints) with no model-specific schema.
- Hermes uses cua-driver (github.com/trycua/cua) for platform plumbing; agents should call the documented Hermes-level computer_use actions, not raw cua-driver MCP tools.
- Canonical workflow: capture first with computer_use(action="capture", mode="som", app=...), returning a screenshot with numbered overlays plus an AX-tree index (e.g. #1 AXButton 'Back' @ (12, 80, 28, 28) [Chrome]); AX role names vary by platform (AXButton on macOS, Button on Windows UIA, push button on Linux AT-SPI).
- Click by element index (computer_use(action="click", element=N)) is the most reliable habit, more so than pixel coordinates for many models; coordinates via coordinate=[x, y] and buttons via button=left|right|middle are alternatives.
- Verify after state-changing actions by re-capturing, optionally inline with capture_after=True on the action.
- Capture modes: som (default, screenshot + numbered overlays + AX index, for vision models), vision (plain screenshot), ax (AX tree only, no image, for text-only models).
- Actions documented: capture, click, double_click, right_click, middle_click, drag (from_element/to_element or from/to_coordinate), scroll (direction up|down|left|right, amount in ticks), and type; output was truncated at the type action.
- Related skill: browser.

## Concepts
- computer-use automation
- GUI automation
- accessibility tree (AX)
- background desktop control
- cua-driver
- element indexing

_Importance: 3 · Confidence: 1_
