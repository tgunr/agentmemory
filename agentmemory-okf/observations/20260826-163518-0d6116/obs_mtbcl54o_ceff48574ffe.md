---
type: Search
title: Grep finds gateway service name and bounce_gateway function in tq_switch.sh
description: Locating launchctl restart logic in the turboquant MLX switch script
resource: agentmemory://observation/obs_mtbcl54o_ceff48574ffe
tags: ["launchctl kickstart", "launchd service management", "KeepAlive", "gateway service restart", "shell function definition", "config reload", "search"]
timestamp: 2026-08-27T09:56:07.603633+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 3
confidence: 1
---
# Summary

A grep over tq_switch.sh revealed the script's restart mechanism: the launchd service label is stored in GW as ai.hermes.gateway, and bounce_gateway() restarts it via launchctl kickstart -k so the gateway re-reads its config. The function is called from two places (lines 110 and 145), indicating two code paths trigger a gateway bounce.

## Facts
- Line 28 of tq_switch.sh defines GW=ai.hermes.gateway, the launchd service label
- Lines 70-71 define bounce_gateway(), which runs launchctl kickstart -k "user/$(id -u)/${GW}" with stderr suppressed and chains a following command
- bounce_gateway is invoked at lines 110 and 145
- Line 14 comment: bounce-restarts the gateway (launchctl kickstart -k) so it re-reads config
- Line 68 comment notes launchctl kickstart -k terminates + restarts the service, and mentions KeepAlive
- grep exited with code 0

## Concepts
- launchctl kickstart
- launchd service management
- KeepAlive
- gateway service restart
- shell function definition
- config reload

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 3 · Confidence: 1_
