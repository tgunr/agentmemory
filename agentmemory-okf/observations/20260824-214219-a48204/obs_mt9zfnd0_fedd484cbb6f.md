---
type: discovery
title: Viewed macos-computer-use skill definition
description: post_tool_call hook captured skill_view output for macOS desktop automation skill
resource: agentmemory://observation/obs_mt9zfnd0_fedd484cbb6f
tags: ["macOS desktop automation", "computer_use tool", "background GUI automation", "accessibility tree (AX tree)", "SOM capture mode", "discovery"]
timestamp: 2026-08-26T11:00:10.113603+00:00
source: agentmemory
session_id: 20260824_214219_a48204
importance: 4
confidence: 1
---
# Summary

The post_tool_call hook recorded a skill_view for macos-computer-use, retrieving the full skill definition for background macOS desktop automation. The skill exposes a computer_use tool with SOM/vision/AX capture modes and element-index-based interaction, designed to operate without interrupting the user's active workspace. This establishes how the agent can control macOS GUI applications non-intrusively alongside the user.

## Facts
- Skill name: macos-computer-use, version 1.0.0, platform: macos
- Tags: computer-use, macos, desktop, automation, gui; category: desktop; related skill: browser
- Drives macOS desktop in background via computer_use tool — screenshots, mouse, keyboard, scroll, drag without stealing cursor, keyboard focus, or Spaces
- Actions: capture (modes som/vision/ax), click, double_click, right_click, middle_click, drag, scroll, type, key, wait, list_apps, focus_app; element-index targeting preferred over coordinates
- Background rules: never raise_window unless requested, scope captures to an app, avoid switching Spaces

## Concepts
- macOS desktop automation
- computer_use tool
- background GUI automation
- accessibility tree (AX tree)
- SOM capture mode

## Files
- `skill:macos-computer-use`

_Importance: 4 · Confidence: 1_
