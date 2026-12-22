---
type: CommandRun
title: Inspected agentmemory MCP configuration on macOS device
description: Terminal command checked Zed settings, wrapper script, IP, and crontab for agentmemory
resource: agentmemory://observation/obs_mxubx3v0_a7f053c58453
tags: ["MCP server configuration", "agentmemory wrapper script", "REST API proxy mode", "Zed editor settings", "commandrun"]
timestamp: 2026-12-19T11:23:52.908371+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command was executed to inspect the agentmemory MCP setup. It confirmed Zed has the agentmemory MCP server configured in settings.json with proxy mode enabled, and located the wrapper script that manages the iii-engine and agentmemory service lifecycle. The device IP is 10.1.2.7 and no crontab entries exist for agentmemory.

## Facts
- Zed settings at /Users/davec/.config/zed/settings.json lines 235-242 configure agentmemory MCP with args "-y @agentmemory/mcp", URL default http://mini.local:3111, AGENTMEMORY_FORCE_PROXY=1, AGENTMEMORY_TOOLS=all
- Secret value in Zed settings is redacted: ${AGENTMEMORY_[REDACTED_SECRET]}
- Wrapper script at /Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh starts iii-engine and agentmemory service, registers session per Kilo session, TTL 7200s
- Wrapper uses AGENTMEMORY_DIR=/Volumes/AI/agentmemory, III_BIN=/Users/davec/.local/bin/iii, PID dir $HOME/.agentmemory
- Wrapper maps pve.local:3111 to http://10.1.2.1:3111 to avoid DNS timeouts; exports AGENTMEMORY_FORCE_PROXY=1
- en0 IP address is 10.1.2.7
- crontab -l grep for agentmemory returned exit code 1 (no matches found)

## Concepts
- MCP server configuration
- agentmemory wrapper script
- REST API proxy mode
- Zed editor settings

## Files
- `/Users/davec/.config/zed/settings.json`
- `/Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh`

_Importance: 5 · Confidence: 1_
