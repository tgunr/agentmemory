---
type: Error
title: Terminal command blocked for recursive delete in Hermes single-query mode
description: Safety system prevented rm -rf execution during automated Hermes turn without user approval
resource: agentmemory://observation/obs_mxuecakc_8ed28a04b7cb
tags: ["recursive delete (rm -rf)", "Hermes single-query mode", "command approval safety blocking", "Python cache cleanup (__pycache__, .pytest_cache)", "error"]
timestamp: 2026-12-19T12:31:40.668954+00:00
source: agentmemory
session_id: local-b9b17ad804bc7de3cea1c296259f6374a67493d1823e2497d51f28c924347c60
importance: 5
confidence: 1
---
# Summary

A terminal command using rm -rf to remove Python cache directories and create a zip archive was blocked by the safety system. The block occurred because the command ran in Hermes single-query mode without a user present to approve dangerous operations. The system recommends enabling single_query_mode approval in config.yaml to permit such commands in automated Hermes turns.

## Facts
- Tool: terminal; command attempted cleanup of .pytest_cache and __pycache__ directories then zipped amazon-access project skeleton
- Blocked reason: Command flagged as dangerous (recursive delete) in single-query run (-q) started by Hermes turn, no user present to approve
- Suggested fix: Set approvals.single_query_mode: approve in config.yaml to allow dangerous commands in single-query mode
- Task ID: 3d6fba3b-3882-4a48-b062-028e3341fa1e; Tool call ID: call_ec707de1868ccffa9fbca3c2; Duration: 311ms
- Target path: /home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/

## Concepts
- recursive delete (rm -rf)
- Hermes single-query mode
- command approval safety blocking
- Python cache cleanup (__pycache__, .pytest_cache)

## Files
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/`
- `config.yaml`

_Importance: 5 · Confidence: 1_
