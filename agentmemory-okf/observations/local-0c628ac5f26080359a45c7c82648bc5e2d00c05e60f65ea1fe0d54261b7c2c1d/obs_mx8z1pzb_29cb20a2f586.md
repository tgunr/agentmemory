---
type: CommandRun
title: Process hierarchy and gateway logs investigation
description: Inspecting process tree for Hermes gateway and desktop app
resource: agentmemory://observation/obs_mx8z1pzb_29cb20a2f586
tags: ["process hierarchy", "git-based recovery", "bootstrap script", "launchd", "commandrun"]
timestamp: 2026-12-04T12:40:23.495627+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

The user executed a diagnostic command to inspect the relationship between the Hermes gateway, the desktop app, and the parent processes. The output reveals a sophisticated self-repairing Python bootstrap process used by the hermes-agent.

## Facts
- PID 21624 is a python3 process running a complex closure repair script from /Users/davec/.hermes/hermes-agent
- PID 21521 is launchd ai.hermes.gateway
- PID 18219 is the desktop application
- The python process (21624) is implementing a git-based recovery mechanism involving hermes-update-pull and hermes-update-recovery

## Concepts
- process hierarchy
- git-based recovery
- bootstrap script
- launchd

## Files
- `/Users/davec/.hermes/hermes-agent`
- `~/.hermes/gateway-starts.log`

_Importance: 5 · Confidence: 1_
