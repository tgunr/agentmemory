---
type: FileRead
title: agentmemory wrapper script for MCP server startup
description: Bash wrapper managing iii-engine, REST service, and per-session registration for the agentmemory MCP server
resource: agentmemory://observation/obs_mxvy12lv_4c6634d2c319
tags: ["agentmemory MCP server", "iii-engine", "session registration and TTL", "launchd service management", "Redis", "REST API proxy mode", "SQLite versus local KV", "Bash wrapper script", "fileread"]
timestamp: 2026-12-20T14:30:35.633893+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

The script is the entry point that keeps the agentmemory MCP server running and bound to a session. It manages the iii-engine process on port 3111, routes memory operations through the REST API in proxy mode, and reuses or creates a session keyed by Kilo PID with a two-hour TTL. Understanding it matters because the environment depends on launchd-managed services rather than spawning processes from external volumes.

## Facts
- Script path is /Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh; it starts iii-engine plus the agentmemory service if needed and launches the MCP server, auto-registering a session per Kilo session.
- Sets AGENTMEMORY_FORCE_PROXY=1 so all memory operations go through the REST API (SQLite) instead of the local JSON KV store.
- Paths: AGENTMEMORY_DIR=/Volumes/AI/agentmemory, III_BIN=/Users/davec/.local/bin/iii, III_CONFIG=/Volumes/AI/agentmemory/dist/iii-config.yaml, PID_DIR=$HOME/.agentmemory, PID files iii-engine.pid and agentmemory-service.pid, session file current-session.
- REST_URL defaults to http://localhost:3111 and rewrites pve.local:3111 to 10.1.2.1:3111 to avoid DNS timeouts; REDIS_URL defaults to redis://localhost:6379.
- Session reuse requires the stored PID to equal the wrapper's parent PID (PPID) and elapsed time under SESSION_TTL=7200 seconds (2 hours); otherwise it calls /Volumes/AI/agentmemory-kilo-hooks/session-start.sh with $PWD and persists PID, timestamp, and session ID.
- Starts iii-engine in background with logs to /tmp/iii-engine.log and waits up to 15 seconds (15 x 1s) for a listener on TCP port 3111.
- Deliberately does not spawn node dist/index.mjs from /Volumes/AI/agentmemory because macOS stdio/launchd cannot read external volumes (EPERM); the agentmemory REST service must run via launchd plist com.github.agentmemory using the npm copy at /opt/homebrew/lib/node_modules/@agentmemory/agentmemory.

## Concepts
- agentmemory MCP server
- iii-engine
- session registration and TTL
- launchd service management
- Redis
- REST API proxy mode
- SQLite versus local KV
- Bash wrapper script
- EPERM external volume mount

## Files
- `/Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh`
- `/Volumes/AI/agentmemory-kilo-hooks/session-start.sh`
- `/Volumes/AI/agentmemory/dist/iii-config.yaml`
- `/opt/homebrew/lib/node_modules/@agentmemory/agentmemory`
- `/Users/davec/.local/bin/iii`

_Importance: 4 · Confidence: 1_
