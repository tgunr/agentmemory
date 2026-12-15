---
type: CommandRun
title: Agent Management Command
description: Termination and Resumption of Agent Services
resource: agentmemory://observation/obs_mwtcfwsm_f124cb855e34
tags: ["Agent management", "commandrun"]
timestamp: 2026-11-23T14:11:01.697685+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 9
confidence: 1
---
# Summary

The command safely unloads the agent, terminates its processes, and restarts them, ensuring clean service termination and resumption. The health check confirms successful resumption with status 200.

## Facts
- Executed command: launchctl
- Unmounted launch agent: ~/Library/LaunchAgents/com.github.agentmemory.plist
- Killed processes: iii --config, dist/index.mjs
- Looped 21 times before restarting

## Concepts
- Agent management

## Files
- `~/Library/LaunchAgents/com.github.agentmemory.plist`

_Importance: 9 · Confidence: 1_
