---
type: Search
title: Found computer_use desktop control tool
description: Searched for macOS desktop screenshot/control capabilities
resource: agentmemory://observation/obs_mv2qe19a_f676fb64f526
tags: ["computer_use", "cua-driver", "desktop automation", "macOS window control", "search"]
timestamp: 2026-10-10T18:31:59.706803+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

A tool_search was performed to find desktop screenshot and window control capabilities for macOS. The search returned the computer_use plugin, which provides cross-platform desktop automation via cua-driver with background-first input delivery and a verdict-based escalation model. This is relevant for potentially controlling or previewing the Hermes app window.

## Facts
- Searched queries: "computer use desktop screenshot macOS control app" and "desktop preview Hermes app window UI screenshot"
- Both queries matched the "computer_use" plugin tool
- computer_use drives desktop via cua-driver: screenshots, mouse, keyboard, scroll, drag
- Supported platforms: macOS, Windows, Linux
- Input is background-first: routes to target window without stealing cursor or focus; works on hidden/minimized windows
- Results carry a verdict field; escalation options include pixel coordinates or delivery_mode='foreground'

## Concepts
- computer_use
- cua-driver
- desktop automation
- macOS window control

_Importance: 4 · Confidence: 1_
