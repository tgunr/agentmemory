---
type: CommandRun
title: systemctl check shows mcp-agentmemory service disabled
description: Post-tool-call hook capturing terminal command execution
resource: agentmemory://observation/obs_mxv0ckiq_f0e95f7c865f
tags: ["systemd user service", "mcp-agentmemory", "systemctl is-enabled", "commandrun"]
timestamp: 2026-12-19T22:47:45.122984+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal command inspected systemd user environment variables and the enabled state of the mcp-agentmemory service. The service is reported as disabled, causing the overall command to exit with code 1 even though the environment variable portion returned exit 0. This indicates the MCP agent memory service is not configured to start automatically.

## Facts
- Command checked systemd user environment variables matching OPENAI|AGENTMEMORY|KILO patterns
- Command checked if mcp-agentmemory user service is enabled
- Tool output: "exit 0\ndisabled" with exit_code 1
- mcp-agentmemory service is disabled; is-enabled returned non-zero exit code
- Command duration: 1433ms
- Tool call ID: call_2cec01277bf4b98342d24587

## Concepts
- systemd user service
- mcp-agentmemory
- systemctl is-enabled

_Importance: 4 · Confidence: 1_
