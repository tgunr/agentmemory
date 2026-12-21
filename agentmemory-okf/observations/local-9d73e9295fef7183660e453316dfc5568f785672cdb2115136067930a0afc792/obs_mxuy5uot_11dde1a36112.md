---
type: CommandRun
title: Inspect Hermes approvals configuration
description: Searched ~/.hermes/config.yaml and saved approval files; exit code 1
resource: agentmemory://observation/obs_mxuy5uot_11dde1a36112
tags: ["Hermes configuration", "approvals", "shell command", "config.yaml", "commandrun"]
timestamp: 2026-12-19T21:46:32.477020+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the Hermes configuration to check approval settings and saved approval files. It found an approvals section in ~/.hermes/config.yaml but no saved approval JSON files existed. The command exited with code 1, indicating an error state.

## Facts
- Command ran grep on ~/.hermes/config.yaml for "approvals" and listed ~/.hermes files matching approv/permission
- config.yaml approvals section: cron_mode: deny, destructive_slash_confirm: false, mcp_reload_confirm: true, mode: smart, timeout: 600
- No saved approvals files found: approved_commands.json, approvals.json, saved_approvals.json all absent
- Command exited with code 1 and status error
- Task ID: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792

## Concepts
- Hermes configuration
- approvals
- shell command
- config.yaml

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
