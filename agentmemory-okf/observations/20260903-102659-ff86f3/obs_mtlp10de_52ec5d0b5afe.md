---
type: CommandRun
title: Blocked curl pipe to python3 fetch
description: Attempt to fetch Kilo AI gateway usage/billing docs via a piped command was blocked by security scan.
resource: agentmemory://observation/obs_mtlp10de_52ec5d0b5afe
tags: ["security scan blocking pipe to interpreter", "curl piped to python3", "tirith and vet command alternatives", "approvals.single_query_mode config", "commandrun"]
timestamp: 2026-09-03T15:42:05.086291+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 3
confidence: 1
---
# Summary

The agent tried to fetch and strip documentation from the Kilo AI gateway usage and billing page using curl piped into python3. A security policy blocked the command before execution, so no content was retrieved and the task needs an alternative non-piped or approved approach.

## Facts
- Command attempted: curl -s https://kilo.ai/docs/gateway/usage-and-billing | python3 /tmp/strip.py
- Security scan blocked it with HIGH severity for piping curl output directly to the python3 interpreter, which would execute downloaded content without inspection.
- Result was status blocked with exit_code -1 and empty output.
- Suggested safer alternatives were tirith run https://kilo.ai/docs/gateway/usage-and-billing or vet https://kilo.ai/docs/gateway/usage-and-billing; vet single-query mode (-q) runs without a user present to approve it.
- Config note: allowing dangerous commands in single-query mode requires approvals.single_query_mode: approve in config.yaml.

## Concepts
- security scan blocking pipe to interpreter
- curl piped to python3
- tirith and vet command alternatives
- approvals.single_query_mode config

## Files
- `/tmp/strip.py`

_Importance: 3 · Confidence: 1_
