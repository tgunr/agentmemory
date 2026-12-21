---
type: CommandRun
title: Terminal command blocked by safety policy
description: curl pipeline to kilo.ai docs blocked in single-query mode
resource: agentmemory://observation/obs_mtlp0dlk_cbe4e2c090dd
tags: ["command safety blocking", "single-query mode approval", "kilo.ai gateway API documentation", "commandrun"]
timestamp: 2026-09-03T15:41:35.572500+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 4
confidence: 1
---
# Summary

A terminal command to fetch and strip HTML from the kilo.ai gateway API reference was blocked by the safety system because it used python3 -c for inline script execution. The block occurred in single-query mode where no user is available to approve dangerous commands. No documentation content was retrieved; the system indicates that enabling approvals.single_query_mode in config.yaml would permit such commands.

## Facts
- Attempted command: curl https://kilo.ai/docs/gateway/api-reference | python3 -c "HTML stripping script"
- Exit code: -1, status: blocked
- Block reason: script execution via -c flag flagged as dangerous
- Single-query mode runs without a user present to approve dangerous commands
- Suggested fix: set approvals.single_query_mode: approve in config.yaml
- No output was produced; command did not execute

## Concepts
- command safety blocking
- single-query mode approval
- kilo.ai gateway API documentation

## Files
- `config.yaml`

_Importance: 4 · Confidence: 1_
