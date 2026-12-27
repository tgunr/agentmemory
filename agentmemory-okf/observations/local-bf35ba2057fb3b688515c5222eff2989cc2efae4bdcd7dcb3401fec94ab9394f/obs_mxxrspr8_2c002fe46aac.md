---
type: discovery
title: computer_use tool capabilities described via tool_describe
description: post_tool_call hook revealing desktop automation interface
resource: agentmemory://observation/obs_mxxrspr8_2c002fe46aac
tags: ["desktop automation", "computer_use tool", "SOM numbered element overlays", "accessibility tree (AX)", "verdict-driven workflow", "background-FIRST input delivery", "cua-driver", "discovery"]
timestamp: 2026-12-21T21:11:40.388306+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 5
confidence: 1
---
# Summary

The agent called tool_describe to inspect the computer_use tool, discovering a cross-platform desktop automation interface that drives the desktop via cua-driver. The tool supports screenshot capture with numbered element overlays (SOM mode), mouse/keyboard actions, and a verdict-driven workflow where actions are confirmed via re-capture rather than repeated blindly. Input delivery defaults to background-FIRST so it works on hidden or minimized windows without disrupting user focus.

## Facts
- Tool name: computer_use, inspected via tool_describe with names=["computer_use"]
- Call duration: 1321 ms, status: ok, no error
- Supported actions: capture, click, double_click, right_click, middle_click, drag, scroll, type, key, set_value, wait, list_apps, list_windows, focus_app
- Capture modes: som (screenshot with numbered element overlays plus AX tree), vision (plain screenshot), ax (accessibility tree only)
- Platforms: macOS, Windows, Linux; input is background-FIRST by default, routes to target window without stealing cursor or focus
- Workflow: capture with mode='som', then click by 1-based element index; re-capture after state-changing actions or use capture_after=true
- Each result carries a verdict dictating next step; never repeat confirmed input, re-capture to verify unverifiable input before retrying
- Pixel coordinates use [x, y] array relative to captured window top-left origin; modifiers include cmd, shift, option, alt, ctrl, fn, win, windows, super, meta
- set_value selects matching option directly for select/popup/slider elements without opening native menu or stealing focus

## Concepts
- desktop automation
- computer_use tool
- SOM numbered element overlays
- accessibility tree (AX)
- verdict-driven workflow
- background-FIRST input delivery
- cua-driver

_Importance: 5 · Confidence: 1_
