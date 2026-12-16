---
type: CommandRun
title: Inspect warp-oss log for errors
description: Tail last 25 lines and count [ERROR] entries in warp-oss.log
resource: agentmemory://observation/obs_mxosllfn_b045f53da693
tags: ["log analysis", "GUI event handling", "Rust warpui_core", "commandrun"]
timestamp: 2026-12-15T14:24:12.227051+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 3
confidence: 1
---
# Summary

The agent attempted to diagnose issues by checking the warp-oss system logs. No explicit [ERROR] entries were found, though some [WARN] messages related to GUI event handling were observed during window resizing and workspace updates.

## Facts
- Command exited with code 1 because grep found no matches for "[ERROR]"
- Log entries show frequent window resizing and workspace saving actions
- One warning found: [WARN] [warpui_core::elements::gui::hoverable] regarding back-to-back synthetic MouseMoved events
- The log path is ~/Library/Logs/warp-oss.log

## Concepts
- log analysis
- GUI event handling
- Rust warpui_core

## Files
- `~/Library/Logs/warp-oss.log`

_Importance: 3 · Confidence: 1_
