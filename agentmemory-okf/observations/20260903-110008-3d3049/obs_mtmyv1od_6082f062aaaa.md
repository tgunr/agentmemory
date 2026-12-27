---
type: CommandRun
title: BetterTouchTool menubar preferences query returned empty
description: post_tool_call hook via terminal
resource: agentmemory://observation/obs_mtmyv1od_6082f062aaaa
tags: ["macOS defaults", "BetterTouchTool", "menubar", "status item", "commandrun"]
timestamp: 2026-09-04T13:05:09.179118+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 2
confidence: 1
---
# Summary

A terminal command searched BetterTouchTool's macOS defaults domain for menubar, status item, and show icon settings but returned no matches. The empty result suggests either the preference domain is absent or none of those keys are configured. This indicates BetterTouchTool may not be installed or its menubar visibility settings are at defaults.

## Facts
- Command: defaults read com.hnc.Bettertouchtool 2>/dev/null | grep -i "menubar\|statusitem\|showicon" | head -30
- Exit code: 0
- Output: empty string
- Target macOS defaults domain: com.hnc.Bettertouchtool

## Concepts
- macOS defaults
- BetterTouchTool
- menubar
- status item

_Importance: 2 · Confidence: 1_
