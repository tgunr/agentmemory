---
type: CommandRun
title: Agentmemory data directory config check
description: Compared AGENTMEMORY_DATA_DIR across environment and systemd files
resource: agentmemory://observation/obs_mxu8ghct_2286ed5823d5
tags: ["AGENTMEMORY_DATA_DIR", "environment precedence", "systemd user service", "MCP agentmemory", "data directory configuration", "commandrun"]
timestamp: 2026-12-19T09:46:58.397261+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

A terminal diagnostic checked AGENTMEMORY_DATA_DIR in the agentmemory env files, CLI defaults, and systemd startup configuration. It found two different data directory values depending on which env file is loaded: /home/davec/agentmemory in the user ~/.agentmemory/.env and /home/davec/data/agentmemory in the service env file. This mismatch could affect where agentmemory stores state and should be reconciled if both paths are intended.

## Facts
- ~/.agentmemory/.env line 127 sets AGENTMEMORY_DATA_DIR=/home/davec/agentmemory; line 87 is a comment mentioning /Volumes/AI/agentmemory.
- /opt/mcp/agentmemory/agentmemory.env line 3 sets AGENTMEMORY_DATA_DIR=/home/davec/data/agentmemory.
- CLI dist/cli.mjs builds AGENTMEMORY_DATA_DIR from options.dataDir and also sets AGENTMEMORY_RUNTIME_DIR to the same dataDir; it can inject AGENTMEMORY_ENV_FILE when filteredEnvFile is present.
- /opt/mcp/agentmemory/start.sh changes to /opt/mcp/agentmemory.
- systemd user service mcp-agentmemory.service uses WorkingDirectory=/opt/mcp/agentmemory, EnvironmentFile=-/opt/mcp/agentmemory/agentmemory.env, ExecStart=/opt/mcp/agentmemory/start.sh, and ExecStop=/usr/bin/node /opt/mcp/agentmemory/dist/cli.mjs stop.
- Service logs are appended to /opt/mcp/logs/agentmemory.log and /opt/mcp/logs/agentmemory.err.log.

## Concepts
- AGENTMEMORY_DATA_DIR
- environment precedence
- systemd user service
- MCP agentmemory
- data directory configuration

## Files
- `/home/davec/.agentmemory/.env`
- `/opt/mcp/agentmemory/agentmemory.env`
- `/opt/mcp/agentmemory/dist/cli.mjs`
- `/opt/mcp/agentmemory/start.sh`
- `/home/davec/.config/systemd/user/mcp-agentmemory.service`
- `/opt/mcp/logs/agentmemory.log`
- `/opt/mcp/logs/agentmemory.err.log`

_Importance: 4 · Confidence: 1_
