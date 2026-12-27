---
type: CommandRun
title: Checked agentmemory data directory configuration
description: Diagnostic command to locate AGENTMEMORY_DATA_DIR and inspect compose data dir
resource: agentmemory://observation/obs_mxu6kwsi_8ad0606fdb5b
tags: ["agentmemory data directory", "AGENTMEMORY_DATA_DIR env var", "MCP server configuration", "Docker compose data dir", "nohup log file", "commandrun"]
timestamp: 2026-12-19T08:54:25.794247+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 2
confidence: 1
---
# Summary

A terminal command was run to determine where the agentmemory MCP server stores its data. It found the env var set to /home/davec/agentmemory in the user's dotenv file, while a separate compose directory /home/davec/data/agentmemory holds a nohup log and compose folder; the referenced filtered env file was missing, indicating a mismatch or missing setup artifact to resolve.

## Facts
- ls -d confirmed /home/davec/data/agentmemory exists
- ~/.agentmemory/.env line 127 contains uncommented AGENTMEMORY_DATA_DIR=/home/davec/agentmemory
- /opt/mcp/agentmemory/data/compose/.agentmemory-filtered.env does not exist (grep returned "No such file or directory")
- /home/davec/data/agentmemory contains agentmemory.nohup (1481 bytes, dated May 19 2026) and a compose directory (drwx------, created Dec 19 01:40)

## Concepts
- agentmemory data directory
- AGENTMEMORY_DATA_DIR env var
- MCP server configuration
- Docker compose data dir
- nohup log file

## Files
- `/home/davec/data/agentmemory`
- `/home/davec/agentmemory`
- `/home/davec/.agentmemory/.env`
- `/opt/mcp/agentmemory/data/compose/.agentmemory-filtered.env`

_Importance: 2 · Confidence: 1_
