---
type: CommandRun
title: Dangerous terminal command blocked in single-query mode
description: Hermes turn attempted SSH file transfer with rm -rf in single-query mode
resource: agentmemory://observation/obs_mxuehyrk_8f016bd12357
tags: ["terminal command blocking", "single-query mode approvals", "config.yaml approvals.single_query_mode", "Hermes kanban workspace", "SSH file transfer", "commandrun"]
timestamp: 2026-12-19T12:36:05.312167+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 5
confidence: 1
---
# Summary

A terminal command run through the Hermes tool was blocked because it contained rm -rf in a root path and was executed in single-query mode without a user present to approve it. The command intended to archive files from /home/davec/.hermes/kanban/workspaces/t_cfb53eb2 and transfer them via SSH to pro.local at /tmp/popclip-e2e. To permit such dangerous commands in single-query mode, the config.yaml setting approvals.single_query_mode must be set to approve.

## Facts
- Terminal command was blocked: status=error, exit_code=-1, duration=46ms
- Command attempted: cd into Hermes kanban workspace, tar Hermes.popclipext/tools/INTEGRATION.md, pipe via SSH to pro.local to rm -rf /tmp/popclip-e2e and extract
- Block reason: delete in root path flagged as dangerous; single-query run (-q) started by Hermes turn, not a user present to approve
- Suggested fix: set approvals.single_query_mode: approve in config.yaml to allow dangerous commands in single-query mode
- Task ID: 7df0dabc-304a-4671-8af9-f55040d946ca; Tool call ID: call_b06928c3719ff550e4603931

## Concepts
- terminal command blocking
- single-query mode approvals
- config.yaml approvals.single_query_mode
- Hermes kanban workspace
- SSH file transfer

## Files
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/Hermes.popclipext`
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/tools`
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/INTEGRATION.md`
- `/tmp/popclip-e2e`
- `config.yaml`

_Importance: 5 · Confidence: 1_
