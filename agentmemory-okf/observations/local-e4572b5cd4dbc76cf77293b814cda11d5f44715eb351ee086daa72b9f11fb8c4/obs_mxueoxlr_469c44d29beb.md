---
type: CommandRun
title: Terminal command blocked due to recursive delete in single-query mode
description: Hermes post_tool_call observation
resource: agentmemory://observation/obs_mxueoxlr_469c44d29beb
tags: ["recursive delete (rm -rf)", "single-query mode", "approvals.single_query_mode config", "diff directories", "Hermes.popclipext.zip", "commandrun"]
timestamp: 2026-12-19T12:41:30.399859+00:00
source: agentmemory
session_id: local-e4572b5cd4dbc76cf77293b814cda11d5f44715eb351ee086daa72b9f11fb8c4
importance: 5
confidence: 1
---
# Summary

A terminal command intended to extract and recursively diff two Hermes.popclipext.zip attachments was blocked by the safety system because it contained rm -rf (recursive delete). The block occurred in single-query mode (-q) initiated by a Hermes turn without a user present to approve dangerous commands. The error suggests setting approvals.single_query_mode: approve in config.yaml to permit such commands.

## Facts
- Blocked terminal command: cd /tmp && rm -rf z910 z731 && mkdir z910 z731 && cd z910 && unzip -q /home/davec/.hermes/kanban/attachments/t_910c8483/Hermes.popclipext.zip && cd ../z731 && unzip -q /home/davec/.hermes/kanban/attachments/t_73196033/Hermes.popclipext.zip && cd .. && diff -r z910 z731; echo "diff exit=$?"
- Block reason: dangerous command (recursive delete) flagged; single-query run (-q) started by Hermes turn, no user present to approve
- Error status: blocked, exit_code: -1, duration_ms: 482, is_error: true
- To allow dangerous commands in single-query mode, set approvals.single_query_mode: approve in config.yaml
- Tool call ID: call_6b40a5d3677d15eb052fa3da; task ID: 19b92899-74fb-4030-a553-7536eb47a7c9

## Concepts
- recursive delete (rm -rf)
- single-query mode
- approvals.single_query_mode config
- diff directories
- Hermes.popclipext.zip

## Files
- `/home/davec/.hermes/kanban/attachments/t_910c8483/Hermes.popclipext.zip`
- `/home/davec/.hermes/kanban/attachments/t_73196033/Hermes.popclipext.zip`
- `config.yaml`

_Importance: 5 · Confidence: 1_
