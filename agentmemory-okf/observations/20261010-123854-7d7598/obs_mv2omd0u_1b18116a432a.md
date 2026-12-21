---
type: Search
title: Tool search found desktop automation and window inspection tools
description: Discovery of computer_use and read_window_below capabilities
resource: agentmemory://observation/obs_mv2omd0u_1b18116a432a
tags: ["desktop automation", "screen capture", "cua-driver", "background-first input", "window introspection", "foreground escalation", "search"]
timestamp: 2026-10-10T17:42:28.969115+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 4
confidence: 1
---
# Summary

The tool search surfaced two relevant desktop capabilities: computer_use for screen and input automation, and read_window_below for identifying the window behind the current desktop. These are useful for screenshot and window-context tasks but require respecting background-first input and escalation rules.

## Facts
- tool_search ran queries "computer use screenshot" and "desktop capture apps"; total_available was 169.
- computer_use is a plugin tool from source_name computer_use that drives the desktop via cua-driver for screenshots, mouse, keyboard, scroll, and drag on macOS, Windows, and Linux.
- computer_use input is background-first by default: delivery routes to the target window without stealing the user's cursor or focus and can work on hidden or minimized windows; escalation uses pixel coordinates or delivery_mode foreground, which briefly fronts the window and requires separate approval; each result includes a verdict with the next step.
- read_window_below is a plugin tool from source_name desktop_ui that identifies the app window directly behind the Hermes desktop window and returns JSON with window app, title, bounds, id, frontmost, and platform.
- read_window_below is metadata only and never captures pixels; title may be empty when the OS withholds it and is noted in note, and when windows cannot be enumerated it returns error and platform so that should be relayed instead of retried.

## Concepts
- desktop automation
- screen capture
- cua-driver
- background-first input
- window introspection
- foreground escalation

_Importance: 4 · Confidence: 1_
