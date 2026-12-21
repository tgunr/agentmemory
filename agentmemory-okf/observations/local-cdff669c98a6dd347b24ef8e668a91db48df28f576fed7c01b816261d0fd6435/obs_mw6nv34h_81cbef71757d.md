---
type: discovery
title: Discovered computer_use tool capabilities via tool_describe
description: Desktop automation tool description: screenshot capture, input injection, and escalation verdicts
resource: agentmemory://observation/obs_mw6nv34h_81cbef71757d
tags: ["computer use", "desktop automation", "cua-driver", "SOM / accessibility tree capture", "background input delivery", "verdict escalation", "tool_describe", "discovery"]
timestamp: 2026-11-07T17:12:03.470445+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 3
confidence: 1
---
# Summary

The agent queried tool_describe for the computer_use tool and received its full capability description: it uses cua-driver for cross-platform desktop control with background-first input routing that preserves user focus. The critical protocol is the capture → click-by-element-index → re-capture loop, plus following each result's `verdict` for escalation to pixel coordinates or foreground delivery. This matters because it defines how the agent should safely and verifiably interact with GUI applications.

## Facts
- computer_use drives the desktop via cua-driver: screenshots, mouse, keyboard, scroll, and drag across macOS, Windows, and Linux.
- Input delivery is background-FIRST, not background-only: by default it routes to the target window without stealing the user's cursor or focus, and works on hidden or minimized windows.
- When a result's `verdict` says to escalate, climb to pixel coordinates or `delivery_mode='foreground'` (briefly fronts the window; requires separate approval).
- Each result carries a `verdict` with the next step; never repeat confirmed input, and re-capture to verify an unverifiable input before retrying.
- Workflow: action='capture' (mode='som' gives numbered element overlays), then click by `element` index; re-capture after state-changing actions or pass capture_after=true.
- Image captures include a shareable `screenshot_path`; deliver it via the platform's MEDIA syntax when the user asks to see it — not for captures used only for control.
- actions: capture, click, double_click, right_click, middle_click, drag, scroll, type, key, set_value, wait, list_apps, list_windows, focus_app. `capture` is free (no side effects); other actions require approval unless auto-approved.
- Use `set_value` for select/popup elements and sliders — selects matching option directly without opening the native menu (no focus steal).
- Capture modes: `som` (default; screenshot with numbered overlays plus AX tree), `vision` (plain screenshot), `ax` (accessibility tree only, useful for text-only models).
- Parameters include action, mode, app (name/bundle ID; omitted = frontmost window; 'screen' = composited full-screen grab image-only; 'desktop' = OS desktop/shell surface), pid, window_id, element (1-based SOM index, strongly preferred over coordinates), coordinate [x,y] top-left origin, button (left/right/middle), modifiers (cmd, shift, option, alt, ctrl, fn, win, windows, super, meta), from_element/to_element, from_coordinate/to_coordinate, direction, amount (scroll ticks, default 3).
- Parameter list was truncated in the output.

## Concepts
- computer use
- desktop automation
- cua-driver
- SOM / accessibility tree capture
- background input delivery
- verdict escalation
- tool_describe

_Importance: 3 · Confidence: 1_
