---
type: Observation
title: computer_use tool schema via tool_describe
description: Tool description for desktop automation using cua-driver (macOS/Windows/Linux)
resource: agentmemory://observation/obs_muwfzksy_81f59030f170
tags: ["computer use automation", "cua-driver", "GUI automation", "screen capture / screenshots", "SOM (set-of-mark) element overlays", "accessibility tree (AX)", "background-first input delivery", "verdict-driven retry loop", "observation"]
timestamp: 2026-10-06T08:54:11.982384+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 5
confidence: 1
---
# Summary

An agent queried the tool_describe tool to learn how to use the computer_use desktop automation tool. The description establishes a background-first interaction model with verdict-driven loops, SOM element indexing for reliable clicks, and capture modes suited to different model capabilities. This guidance matters for any subsequent GUI automation to avoid focus stealing, redundant input, or unverified actions.

## Facts
- computer_use drives the desktop via cua-driver: screenshots, mouse, keyboard, scroll, drag, on macOS, Windows, and Linux.
- Input delivery is background-FIRST: default routes to target window without stealing cursor/focus, including hidden/minimized windows; escalation can use pixel coordinates or delivery_mode='foreground' (briefly fronts window, requires separate approval).
- Each result carries a `verdict` with next step; follow it, never repeat confirmed input, and re-capture to verify unverifiable input before retrying.
- Workflow: action='capture' (mode='som' gives numbered element overlays) then click by `element` index; re-capture after state-changing actions or pass capture_after=true.
- Image captures include a shareable `screenshot_path`; deliver via platform MEDIA syntax when the user asks to see it, not for control-only captures.
- `action` enum: capture, click, double_click, right_click, middle_click, drag, scroll, type, key, set_value, wait, list_apps, list_windows, focus_app; capture is side-effect free, all others require approval unless auto-approved.
- `mode` enum: som (default, screenshot + numbered overlays on interactables plus AX tree, click by element index), vision (plain screenshot), ax (accessibility tree only, no image).
- `app` optional limits capture/action to one app by name or bundle ID; omitted = frontmost window; app='screen' = composited full-screen grab (image only, no clickable elements); app='desktop' = OS desktop/shell surface with elements.
- `element` is the 1-based SOM index from last capture(mode='som'), strongly preferred over raw coordinates; `coordinate` is [x,y] relative to captured window screenshot (top-left origin) only when no element index exists.
- Other params: button (left/right/middle, default left), modifiers (cmd, shift, option, alt, ctrl, fn, win, windows, super, meta), drag via from_element/to_element or from_coordinate/to_coordinate, scroll direction plus amount (default 3 ticks).
- `set_value` is for select/popup elements and sliders — selects matching option directly without opening native menu (no focus steal).
- The returned parameter schema was truncated after the scroll amount default.

## Concepts
- computer use automation
- cua-driver
- GUI automation
- screen capture / screenshots
- SOM (set-of-mark) element overlays
- accessibility tree (AX)
- background-first input delivery
- verdict-driven retry loop
- set_value for selects and sliders

_Importance: 5 · Confidence: 1_
