---
type: FileRead
title: Loaded computer-use skill: background desktop automation guide
description: Skill v2.0.0 for cross-platform GUI driving via the computer_use tool
resource: agentmemory://observation/obs_mt7kkliw_de8c8d3df021
tags: ["computer-use", "desktop automation", "GUI automation", "accessibility tree / AX index", "SOM (set-of-mark) screenshot overlays", "cua-driver", "element-index clicking", "cross-platform automation", "fileread"]
timestamp: 2026-08-24T18:28:34.417271+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 3
confidence: 1
---
# Summary

Loaded the computer-use skill documentation, which defines how to drive the user's desktop in the background via the computer_use tool backed by cua-driver across macOS, Windows, and Linux. The core pattern is capture with SOM overlays and an accessibility-tree index, then act by element index rather than pixel coordinates, then verify with a re-capture. This matters because it establishes the correct tool vocabulary and reliability heuristics before any GUI automation work.

## Facts
- Skill name: computer-use, version 2.0.0; platforms: macos, windows, linux
- Tags: computer-use, desktop, automation, gui, cross-platform; category: desktop; related skill: browser
- Drives the desktop in the background without moving the user's cursor, stealing keyboard focus, or switching virtual desktops/Spaces (explicitly contrasted with pyautogui-style automation)
- Works with any tool-capable model (Claude, GPT, Gemini, local OpenAI-compatible endpoints); no Anthropic-native schema
- Hermes drives cua-driver under the hood; agents should call the Hermes-level computer_use actions, NOT the raw cua-driver MCP tools
- Canonical workflow: (1) capture first with mode=som, (2) click by element index (preferred over pixel coordinates for model reliability), (3) verify by re-capturing
- capture_after=True on an action saves a round-trip by returning the post-action capture inline
- Capture modes: som (default; screenshot + numbered overlays + AX index), vision (plain screenshot), ax (AX tree only, no image — for text-only models)
- AX role labels match host accessibility framework: AXButton (macOS), Button (Windows UIA), push button (Linux AT-SPI); treat as labels, not strict types
- Actions include capture, click, double_click, right_click, middle_click, drag, scroll, type (output truncated)
- capture takes app= to target an app (default: current app); drag supports from_element/to_element or coordinates; scroll takes direction and amount in ticks

## Concepts
- computer-use
- desktop automation
- GUI automation
- accessibility tree / AX index
- SOM (set-of-mark) screenshot overlays
- cua-driver
- element-index clicking
- cross-platform automation
- 桌面自动化
- 屏幕截图

_Importance: 3 · Confidence: 1_
