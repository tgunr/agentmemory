---
type: CommandRun
title: Inspected ai.hermes.gateway launchd KeepAlive and ThrottleInterval
description: Checked LaunchAgent plist for respawn throttling behavior
resource: agentmemory://observation/obs_mx8zh28n_349172c67daf
tags: ["launchd", "LaunchAgents", "KeepAlive", "ThrottleInterval", "process respawn policy", "commandrun"]
timestamp: 2026-12-04T12:52:19.223278+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the ai.hermes.gateway LaunchAgent plist to understand launchd respawn and throttling settings. The findings are relevant to diagnosing whether the gateway restarts too aggressively or is subject to launchd's minimum respawn interval.

## Facts
- Command searched ~/Library/LaunchAgents/ai.hermes.gateway.plist for keepalive and throttle matches and printed lines following the KeepAlive key.
- The plist contains KeepAlive and ThrottleInterval keys; output indicates KeepAlive=true triggers respawn and ThrottleInterval raises launchd's default 10s minimum respawn interval.
- Output also references RestartPreventExitStatus, exit 75, crashes still relaunching, and collisions forever (#89477).

## Concepts
- launchd
- LaunchAgents
- KeepAlive
- ThrottleInterval
- process respawn policy

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 3 · Confidence: 1_
