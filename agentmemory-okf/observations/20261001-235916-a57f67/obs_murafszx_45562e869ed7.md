---
type: CommandRun
title: Regime verification script reports schema and message growth
description: Ran /tmp/hermes-verify-regime.py from /tmp and captured pre/post preflight metrics
resource: agentmemory://observation/obs_murafszx_45562e869ed7
tags: ["regime verification", "preflight check", "schema count", "tool request ratio", "commandrun"]
timestamp: 2026-10-02T18:20:00.522972+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

The verification script compared the BEFORE failures dataset with the AFTER preflight dataset and reported a modest schema increase while message count grew substantially. This indicates preflight added more requests and messages and changed the schema corpus, which is useful for assessing regime boundaries and verification scope.

## Facts
- BEFORE failures: n=116, tools/request=38, schemas=21,239, messages=21,141
- AFTER preflight: n=572, tools/request=39, schemas=22,540, messages=37,369
- Schema delta is 21,239 to 22,540 (+6%)
- Regime boundary is 2026-10-02 00:38 and newest dump is 2026-10-02 13:19
- Command exited with code 0 and no error output

## Concepts
- regime verification
- preflight check
- schema count
- tool request ratio

## Files
- `/tmp/hermes-verify-regime.py`

_Importance: 5 · Confidence: 1_
