---
type: CommandRun
title: Check Agent Memory Worker Status
description: Verifying if the MCP Local agent memory worker is running and listening on port 3111
resource: agentmemory://observation/obs_mxehmwwd_ec477283e5bb
tags: ["process monitoring", "port listening", "MCP Local", "agent memory", "commandrun"]
timestamp: 2026-12-08T09:19:36.205673+00:00
source: agentmemory
session_id: local-05de6f272c3fb843be853827b07b6ebdc7dd468db3ba8046be5207e6795e5c7b
importance: 5
confidence: 1
---
# Summary

The system checked for the presence of the agent memory worker process and the status of port 3111. While the port is active and being used by process 41271 (iii), the specific expected MCP worker process was not found running.

## Facts
- pgrep for 'MCP_Local/agentmemory/dist/index.mjs' returned 'AM worker NOT RUNNING'
- lsof confirms process 41271 (iii) is listening on TCP 127.0.0.1:3111
- The expected worker process name does not match the process currently holding port 3111

## Concepts
- process monitoring
- port listening
- MCP Local
- agent memory

_Importance: 5 · Confidence: 1_
