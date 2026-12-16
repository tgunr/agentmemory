---
type: CommandRun
title: Inspect agentmemory directory and running services
description: Exploring scripts and verifying system processes
resource: agentmemory://observation/obs_mxowi5y6_c2c21a25048f
tags: ["launchctl", "shell scripting", "background services", "agentmemory", "commandrun"]
timestamp: 2026-12-15T16:13:30.654230+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 3
confidence: 1
---
# Summary

The agent inspected the local agentmemory directory to identify available scripts and searched for the specific string 'okf mirror' across the codebase. It also verified active launch agents to understand the background service environment.

## Facts
- Directory /tmp/am-scrub/agentmemory/scripts contains backfill-imported-sessions.sh, check-env-example.mjs, install-launch-agent.js, and skills
- Search for 'okf mirror' in scripts and src yielded no immediate results in the head output
- Running launch agents include com.davec.agentmemory-logrotate and com.github.agentmemory

## Concepts
- launchctl
- shell scripting
- background services
- agentmemory

## Files
- `/tmp/am-scrub/agentmemory/scripts/backfill-imported-sessions.sh`
- `/tmp/am-scrub/agentmemory/scripts/check-env-example.mjs`
- `/tmp/am-scrub/agentmemory/scripts/install-launch-agent.js`
- `/tmp/am-scrub/agentmemory/scripts/skills`

_Importance: 3 · Confidence: 1_
