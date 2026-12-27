---
type: CommandRun
title: turboquant LaunchAgent and hermes gateway help discovered
description: Terminal inspection of LaunchAgents and hermes gateway subcommands
resource: agentmemory://observation/obs_mt9ysgql_0a74cd2d7d4b
tags: ["LaunchAgent plist", "hermes gateway", "systemd/launchd service management", "shell hook auto-approval", "commandrun"]
timestamp: 2026-08-26T10:42:08.442120+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the user's LaunchAgents directory for turboquant-related entries and retrieved hermes gateway help output. The investigation confirmed a com.turboquant.serve.plist LaunchAgent exists and documented the full set of hermes gateway subcommands, including service install/uninstall capabilities and hook acceptance options.

## Facts
- LaunchAgent plist exists at /Users/davec/Library/LaunchAgents/com.turboquant.serve.plist (1012 bytes, created Aug 25 14:28)
- hermes gateway subcommands include: run, start, stop, restart, status, install, uninstall, list, setup, migrate-legacy, enroll
- hermes gateway supports install/uninstall for systemd/launchd background service management
- hermes gateway --accept-hooks flag auto-approves unseen shell hooks without TTY prompt

## Concepts
- LaunchAgent plist
- hermes gateway
- systemd/launchd service management
- shell hook auto-approval

## Files
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`

_Importance: 5 · Confidence: 1_
