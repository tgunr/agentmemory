---
type: CommandRun
title: Extracted restart command handler from slash_commands.py
description: Read lines 720-800 of the gateway slash commands module
resource: agentmemory://observation/obs_mxyf4xyh_0f086276b1d9
tags: ["gateway restart handler", "supervised process restart (exit 75)", "restart notification marker", "dedup marker for platform update deduplication", "commandrun"]
timestamp: 2026-12-22T08:05:02.057307+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal command extracted lines 720-800 from slash_commands.py, revealing the /restart command implementation. The handler writes notification and deduplication markers, sends a restart/draining acknowledgment based on active agent count, and triggers a supervised restart via exit code 75 when running under a service manager or container. This matters because it shows how Hermes gracefully restarts its gateway while preserving requester routing info for post-restart notification.

## Facts
- Command: sed -n 720,800p /home/davec/.hermes/hermes-agent/gateway/slash_commands.py
- Tool: terminal, status: ok, duration: 229ms
- Code shows /restart handler writing .restart_notify.json and .restart_last_processed.json markers
- Handler scopes dedup counter to the triggering platform bot via transport_profile_of
- Exit code 75 used under systemd/launchd/Docker/Podman so supervisor restarts the process
- Next section begins _handle_autoprune_command for low-disk auto-prune decisions

## Concepts
- gateway restart handler
- supervised process restart (exit 75)
- restart notification marker
- dedup marker for platform update deduplication

## Files
- `/home/davec/.hermes/hermes-agent/gateway/slash_commands.py`

_Importance: 5 · Confidence: 1_
