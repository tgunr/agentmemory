---
type: CommandRun
title: Hermes config patch blocked by security restriction
description: post_tool_call hook for patch tool on ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mta05kws_bc52a8d232f8
tags: ["Hermes config", "security-sensitive configuration", "configuration patch refusal", "commandrun"]
timestamp: 2026-08-26T11:20:19.993029+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 5
confidence: 1
---
# Summary

A patch tool call tried to add a new tq08 exec command entry to the Hermes YAML config, positioning it before the existing tq14 and tq27 switch entries. The system blocked the write because ~/.hermes/config.yaml is treated as security-sensitive, instructing the user to modify it manually or via the hermes config CLI instead.

## Facts
- Tool: patch attempted mode=replace on /Users/davec/.hermes/config.yaml
- Change: insert tq08 entry (bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 8, type: exec) before existing tq14 and tq27 entries
- Output: error refusing to write to Hermes config file; agent cannot modify security-sensitive configuration
- Suggested remediation: edit ~/.hermes/config.yaml directly or use 'hermes config' command

## Concepts
- Hermes config
- security-sensitive configuration
- configuration patch refusal

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
