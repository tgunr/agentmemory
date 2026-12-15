---
type: file_edit
title: Update service debugging guide
description: git diff of SKILL.md in service-debugging
resource: agentmemory://observation/obs_muotlhtl_1005d637ca5c
tags: ["service debugging", "port squatting", "process lifecycle", "stdio redirection", "macOS AirPlay Receiver conflict", "file_edit"]
timestamp: 2026-10-01T00:53:00.148906+00:00
source: agentmemory
session_id: 20260930_195248_61be6d
importance: 5
confidence: 1
---
# Summary

The user updated the service debugging skill documentation to include more nuanced troubleshooting steps for port conflicts and silent process failures. This is critical for resolving "false positive" health checks and debugging detached processes.

## Facts
- Added guidance on diagnosing false positives caused by stale PID files or foreign port listeners.
- Identified macOS AirPlay Receiver (commplex-main) as a common source of port 5000 squatting.
- Added debugging steps for daemons using DEVNULL stdio which swallow tracebacks.
- Emphasized checking if the daemon's Python interpreter has the correct dependencies (e.g., avoiding ModuleNotFoundError).

## Concepts
- service debugging
- port squatting
- process lifecycle
- stdio redirection
- macOS AirPlay Receiver conflict

## Files
- `skills/software-development/service-debugging/SKILL.md`

_Importance: 5 · Confidence: 1_
