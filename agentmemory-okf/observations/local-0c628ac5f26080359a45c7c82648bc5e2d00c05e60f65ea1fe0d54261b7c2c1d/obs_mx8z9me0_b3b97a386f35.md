---
type: Search
title: Search for gateway lifecycle and restart patterns
description: Searching lifecycle_guard.py for regex patterns and blocking logic
resource: agentmemory://observation/obs_mx8z9me0_b3b97a386f35
tags: ["process lifecycle management", "regex pattern matching", "self-targeting prevention", "gateway lifecycle pattern", "_GATEWAY_LIFECYCLE_PATTERN", "search"]
timestamp: 2026-12-04T12:46:32.088286+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 6
confidence: 1
---
# Summary

The user searched for lifecycle management and restart patterns within the `lifecycle_guard.py` script. The search revealed how the system identifies and blocks commands that would kill the gateway process, including complex regex logic to differentiate between self-restarts and sibling-profile restarts.

## Facts
- File /Users/davec/.hermes/hermes-agent/cron/lifecycle_guard.py contains regex `_GATEWAY_LIFECYCLE_PATTERN` used to detect gateway restart/stop commands.
- The pattern targets commands like `hermes gateway restart`, `launchctl kickstart ... hermes-gateway`, and `systemctl restart hermes-gateway`.
- Logic distinguishes between "self-targeting" (blocked) and "sibling-profile" restarts (allowed) to prevent accidental process kills during legitimate fleet operations.
- The guard aims to prevent a "laundering" effect where a keepalive job might create a persistent restart loop (bug #62891).

## Concepts
- process lifecycle management
- regex pattern matching
- self-targeting prevention
- gateway lifecycle pattern
- _GATEWAY_LIFECYCLE_PATTERN

## Files
- `/Users/davec/.hermes/hermes-agent/cron/lifecycle_guard.py`

_Importance: 6 · Confidence: 1_
