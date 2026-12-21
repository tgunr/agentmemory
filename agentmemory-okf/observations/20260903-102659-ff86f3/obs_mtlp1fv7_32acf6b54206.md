---
type: CommandRun
title: Security block on curl pipe to python3
description: post_tool_call hook intercepted a dangerous command pattern
resource: agentmemory://observation/obs_mtlp1fv7_32acf6b54206
tags: ["security scanning", "pipe to interpreter", "remote code execution prevention", "単一クエリモード", "single-query mode", "commandrun"]
timestamp: 2026-09-03T15:42:25.168754+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 5
confidence: 1
---
# Summary

A terminal command attempting to fetch API reference docs from kilo.ai and pipe them through a Python strip script was blocked by the security scanner. The pipe-to-interpreter pattern is classified as high risk because it executes downloaded content without prior inspection. The user must use an approved alternative tool or modify config.yaml to permit single-query execution.

## Facts
- Blocked command: curl -s https://kilo.ai/docs/gateway/api-reference | python3 /tmp/strip.py | tail -c 6000
- Exit code: -1, output empty, status: blocked
- Block reason: HIGH severity — pipes output from curl directly to python3 interpreter, executing downloaded content without inspection
- Suggested alternatives: tirith run https://kilo.ai/docs/gateway/api-reference, or vet https://kilo.ai/docs/gateway/api-reference
- To allow dangerous commands in single-query mode, set approvals.single_query_mode: approve in config.yaml

## Concepts
- security scanning
- pipe to interpreter
- remote code execution prevention
- 単一クエリモード
- single-query mode

## Files
- `config.yaml`

_Importance: 5 · Confidence: 1_
