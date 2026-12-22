---
type: discovery
title: computer_use tool interface described
description: tool_describe returned schema and behavior for desktop automation via cua-driver
resource: agentmemory://observation/obs_mv2qe4ft_c9e3be01c64a
tags: ["desktop automation", "cua-driver", "SOM (Set of Markers) element overlays", "verdict-driven workflow", "discovery"]
timestamp: 2026-10-10T18:32:03.830247+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 5
confidence: 1
---
# Summary

The tool_describe call returned the complete schema and operational contract for computer_use, a cross-platform desktop automation tool backed by cua-driver. Its defining characteristics are background-first input delivery, a verdict-driven escalation path, and a capture-then-act workflow using SOM-numbered element indexes. This matters because it defines how the agent can control the desktop safely without disrupting the user's focus or cursor.

## Facts
- computer_use drives the desktop via cua-driver on macOS, Windows, and Linux, supporting screenshots, mouse, keyboard, scroll, and drag
- Default input delivery is background-first, routing to the target window without stealing the user's cursor or focus, and works on hidden or minimized windows
- Every result carries a verdict that dictates the next step; escalate to pixel coordinates or delivery_mode='foreground' when the verdict says to
- Workflow is action='capture' (mode='som' gives numbered element overlays plus the AX tree), then click by element index; re-capture after state-changing actions or use capture_after=true
- Supported actions: capture, click, double_click, right_click, middle_click, drag, scroll, type, key, set_value, wait, list_apps, list_windows, focus_app
- Capture modes: som (default, numbered overlays + accessibility tree), vision (plain screenshot), ax (accessibility tree only, no image)
- set_value selects matching options for select/popup elements and sliders directly without opening native menus or stealing focus

## Concepts
- desktop automation
- cua-driver
- SOM (Set of Markers) element overlays
- verdict-driven workflow

_Importance: 5 · Confidence: 1_
