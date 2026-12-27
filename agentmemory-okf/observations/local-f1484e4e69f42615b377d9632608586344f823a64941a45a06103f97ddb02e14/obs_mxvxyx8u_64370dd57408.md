---
type: CommandRun
title: Checked mcp-agentmemory systemd user unit via SSH
description: SSH to 10.1.2.1 to inspect mcp-agentmemory service; unit not found
resource: agentmemory://observation/obs_mxvxyx8u_64370dd57408
tags: ["systemd user service", "systemctl --user status", "SSH BatchMode", "agentmemory MCP server", "commandrun"]
timestamp: 2026-12-20T14:28:55.370252+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 2
confidence: 1
---
# Summary

A diagnostic SSH check on host 10.1.2.1 attempted to inspect the user-level systemd service "mcp-agentmemory". The service does not exist on that machine, indicating it was either never installed, installed under a different name, or needs to be created/configured.

## Facts
- Executed terminal command over SSH to 10.1.2.1 with BatchMode=yes
- systemctl --user status mcp-agentmemory returned "Unit mcp-agentmemory.service could not be found."
- systemctl --user cat mcp-agentmemory returned "No files found for mcp-agentmemory.service."
- ls ~/.config/systemd/user/*.service filtered for agentmem returned no files
- Command exit code 0; output truncated to ~3500 chars but only 101 bytes total

## Concepts
- systemd user service
- systemctl --user status
- SSH BatchMode
- agentmemory MCP server

_Importance: 2 · Confidence: 1_
