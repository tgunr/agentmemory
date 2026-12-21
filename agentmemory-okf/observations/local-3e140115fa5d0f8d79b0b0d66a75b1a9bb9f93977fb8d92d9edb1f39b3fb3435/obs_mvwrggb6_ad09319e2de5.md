---
type: discovery
title: computer_use tool schema for desktop automation
description: Describes cua-driver capabilities: capture modes, input actions, background-first delivery, and element-based interaction
resource: agentmemory://observation/obs_mvwrggb6_ad09319e2de5
tags: ["computer_use", "cua-driver", "desktop automation", "accessibility tree (AX)", "SOM element overlays", "background-first input delivery", "GUI screenshot verification", "discovery"]
timestamp: 2026-10-31T18:54:57.418351+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 5
confidence: 1
---
# Summary

The agent inspected the computer_use tool schema to understand reliable desktop GUI automation. Key details include background-first input delivery, SOM element-index clicking, and capture-after-state changes, which matter for planning accurate, verified screen interactions.

## Facts
- computer_use drives the desktop via cua-driver: screenshots, mouse, keyboard, scroll, and drag; supports macOS, Windows, and Linux.
- Input delivery is background-first by default, routing to the target window without stealing the user's cursor or focus, including hidden/minimized windows; escalation uses pixel coordinates or delivery_mode='foreground' (briefly fronts the window, separate approval) only when the result verdict says to.
- Each result carries a verdict with the next step; never repeat confirmed input and re-capture to verify an unverifiable action before retrying.
- Standard workflow: action='capture' (mode='som' gives numbered element overlays) then click by element index; re-capture after state-changing actions or pass capture_after=true.
- Image captures include a shareable screenshot_path; deliver it via the platform's MEDIA syntax only when the user asks to see it, not for captures used solely for control.
- Action enum: capture, click, double_click, right_click, middle_click, drag, scroll, type, key, set_value, wait, list_apps, list_windows, focus_app. capture is free; all other actions require approval unless auto-approved.
- Capture mode enum: som (default; screenshot with numbered overlays on every interactable element plus AX tree, click by element index), vision (plain screenshot), ax (accessibility tree only, no image, useful for text-only models).
- app param limits capture/action to one app by name or bundle ID; omitted means frontmost window; app='screen' is a composited full-screen grab (image only, no clickable elements); app='desktop' is the OS desktop/shell surface including wallpaper, icons, taskbar, and its elements.
- set_value is for select/popup elements and sliders, selecting the matching option directly without opening the native menu (no focus steal).
- element is the 1-based SOM index from the last capture(mode='som') and is strongly preferred over raw coordinates.
- coordinate is [x, y] relative to the captured window screenshot with top-left origin; use only when no element index is available.
- Drag uses from_element/to_element or from_coordinate/to_coordinate; scroll uses direction (up/down/left/right) and amount in wheel ticks defaulting to 3; button defaults to left; modifiers include cmd, shift, option, alt, ctrl, fn, win, windows, super, meta.

## Concepts
- computer_use
- cua-driver
- desktop automation
- accessibility tree (AX)
- SOM element overlays
- background-first input delivery
- GUI screenshot verification

_Importance: 5 · Confidence: 1_
