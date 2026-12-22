---
type: file_edit
title: Change launchctl domain from gui/ to user/ in bounce_gateway
description: tq_switch.sh gateway restart function
resource: agentmemory://observation/obs_mta7foyn_d575913d92ed
tags: ["launchctl", "macOS service domain", "bounce_gateway", "launchctl kickstart", "file_edit"]
timestamp: 2026-08-26T14:44:09.109526+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

The bounce_gateway function in tq_switch.sh was edited to use the `user/` launchctl domain instead of `gui/` when restarting the gateway service via launchctl kickstart. This changes which macOS bootstrap domain is targeted during model-switch-related gateway restarts, potentially fixing service restart behavior.

## Facts
- Replaced "gui/$(id -u)/${GW}" with "user/$(id -u)/${GW}" in bounce_gateway() at line 65
- File modified: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Patch succeeded; lint skipped (no linter for .sh files)

## Concepts
- launchctl
- macOS service domain
- bounce_gateway
- launchctl kickstart

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
