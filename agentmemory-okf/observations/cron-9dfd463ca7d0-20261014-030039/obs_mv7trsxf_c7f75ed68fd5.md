---
type: FileRead
title: Inspect agentmemory-wrapper.sh
description: Reviewing shell wrapper for iii-engine and MCP server orchestration
resource: agentmemory://observation/obs_mv7trsxf_c7f75ed68fd5
tags: ["shell wrapper", "process management", "launchd", "MCP server", "iii-engine", "health check", "fileread"]
timestamp: 2026-10-14T08:05:31.822679+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20261014_030039
importance: 5
confidence: 1
---
# Summary

The user inspected the shell wrapper used to initialize the agent memory environment. The script manages the lifecycle of the iii-engine and validates that the core REST service is operational via launchd before handing off control to the MCP server.

## Facts
- The wrapper starts `iii-engine` on port 3111 if not already running.
- The `agentmemory` REST service must be running via a macOS launchd plist (`com.github.agentmemory`).
- Starting the REST service from the SMB-mounted volume `/Volumes/AI/` is avoided to prevent EPERM errors with launchd.
- The script verifies service health via `http://localhost:3111/agentmemory/livez` before launching the MCP server.
- The final command executes `/opt/homebrew/bin/agentmemory-mcp`.

## Concepts
- shell wrapper
- process management
- launchd
- MCP server
- iii-engine
- health check

## Files
- `/Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh`

_Importance: 5 · Confidence: 1_
