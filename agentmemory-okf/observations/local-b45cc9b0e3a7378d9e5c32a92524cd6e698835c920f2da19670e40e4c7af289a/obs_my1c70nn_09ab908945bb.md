---
type: Error
title: systemctl restart blocked by cron safety policy
description: Cron job attempted to restart mcp-agentmemory.service without user approval
resource: agentmemory://observation/obs_my1c70nn_09ab908945bb
tags: ["systemd service management", "cron job safety", "command approval policy", "error"]
timestamp: 2026-12-24T09:05:58.547728+00:00
source: agentmemory
session_id: local-b45cc9b0e3a7378d9e5c32a92524cd6e698835c920f2da19670e40e4c7af289a
importance: 5
confidence: 1
---
# Summary

A terminal command to restart the mcp-agentmemory systemd user service was blocked by the cron safety policy after 35ms. The system flagged systemctl restart as dangerous because cron jobs execute without a user present to approve them. The error suggests setting approvals.cron_mode: approve in config.yaml to permit dangerous commands in cron contexts.

## Facts
- Command "systemctl --user restart mcp-agentmemory.service" was blocked with exit_code -1 after 35ms
- Blocked because cron jobs run without a user present to approve dangerous commands
- To allow dangerous commands in cron, set approvals.cron_mode: approve in config.yaml
- Tool call ID: call-310abdfa-a8e2-40c5-9c51-1de8e0eb2d90, task ID: cron:9dfd463ca7d0:b70a6cc05b18445bb935f9d395ebf2eb

## Concepts
- systemd service management
- cron job safety
- command approval policy

## Files
- `config.yaml`

_Importance: 5 · Confidence: 1_
