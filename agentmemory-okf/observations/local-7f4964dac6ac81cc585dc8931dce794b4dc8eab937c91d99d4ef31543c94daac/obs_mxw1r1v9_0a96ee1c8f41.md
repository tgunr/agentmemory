---
type: Error
title: Terminal command blocked: recursive delete in single-query mode
description: Hermes turn attempted rm -rf without user approval present
resource: agentmemory://observation/obs_mxw1r1v9_0a96ee1c8f41
tags: ["command blocking", "recursive delete", "single-query mode", "config.yaml approvals", "error"]
timestamp: 2026-12-20T16:14:46.581843+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 5
confidence: 1
---
# Summary

A terminal command was blocked by the safety system because it contained a recursive delete (rm -rf) while running in single-query mode (-q) under a Hermes turn without a user present to approve it. The command was testing opportunity_scanner with a malformed YAML config in a temp directory. To permit dangerous commands in single-query mode, approvals.single_query_mode must be set to approve in config.yaml.

## Facts
- Tool: terminal, task_id: c256015a-b8c2-4860-ba2b-562a750c9f83, tool_call_id: call_8f8f52ef36e480fd13ab9f76
- Command blocked as dangerous (recursive delete) in single-query run (-q) started by Hermes turn, no user present to approve
- Remediation: set approvals.single_query_mode: approve in config.yaml
- Command targeted workspace /home/davec/.hermes/kanban/workspaces/t_5539956c and wrote a temp bad.yaml for opportunity_scanner
- Duration: 232 ms, status: error, is_error: true

## Concepts
- command blocking
- recursive delete
- single-query mode
- config.yaml approvals

## Files
- `/home/davec/.hermes/kanban/workspaces/t_5539956c`
- `config.yaml`

_Importance: 5 · Confidence: 1_
