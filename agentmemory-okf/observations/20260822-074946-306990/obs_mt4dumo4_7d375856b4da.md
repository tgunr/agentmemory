---
type: CommandRun
title: basic-memory MCP server fails to start due to config permission error
description: Verifying basic-memory MCP connection on ports 3112/3113
resource: agentmemory://observation/obs_mt4dumo4_7d375856b4da
tags: ["MCP server", "basic-memory", "config file permission error", "lsof port check", "commandrun"]
timestamp: 2026-08-22T12:57:06.626764+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 4
confidence: 1
---
# Summary

The user attempted to verify the basic-memory MCP server by running its help and start commands. Both failed because the config file at /Users/davec/.basic-memory/config.json references /Volumes/Work, which the current user cannot access. The MCP server did not start on ports 3112 or 3113; lsof confirmed only unrelated localhost services were listening. The config file must be fixed or deleted before the MCP server can run.

## Facts
- Ran `basic-memory mcp --help` and `basic-memory mcp` with 10s timeout to verify MCP connection
- Both commands failed: `Error: failed to load config from /Users/davec/.basic-memory/config.json`
- Underlying cause: `[Errno 13] Permission denied: '/Volumes/Work'` — config references an inaccessible path
- Error message suggests: `Fix or delete the file and re-run.`
- Ports 3112 and 3113 were not occupied by basic-memory; lsof showed unrelated services (ksysguard PID 1301, node cs-auth-svr PID 1841) on other localhost ports

## Concepts
- MCP server
- basic-memory
- config file permission error
- lsof port check

## Files
- `/Users/davec/.basic-memory/config.json`
- `/Users/davec/.local/bin/basic-memory`

_Importance: 4 · Confidence: 1_
