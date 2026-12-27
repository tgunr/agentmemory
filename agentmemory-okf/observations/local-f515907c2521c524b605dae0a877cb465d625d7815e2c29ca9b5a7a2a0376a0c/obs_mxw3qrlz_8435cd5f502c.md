---
type: Error
title: Terminal command blocked: recursive delete in single-query Hermes turn
description: post_tool_call hook output; tool_call_id toolu_bdrk_012QudRFU8o9VHXkzqxuQCzR
resource: agentmemory://observation/obs_mxw3qrlz_8435cd5f502c
tags: ["recursive delete blocking", "single-query mode approval", "config.yaml source toggle", "Hermes turn safety policy", "error"]
timestamp: 2026-12-20T17:10:32.519756+00:00
source: agentmemory
session_id: local-f515907c2521c524b605dae0a877cb465d625d7815e2c29ca9b5a7a2a0376a0c
importance: 5
confidence: 1
---
# Summary

A terminal command chain was blocked by the safety system because it contained rm -rf (recursive delete). The run was a single-query (-q) Hermes turn without a user present to approve dangerous commands. The command also attempted to modify config.yaml to disable the LightBurn vendor blog source, run the opportunity scanner twice, parse reports, and run unit tests. An alternative approach avoiding rm -rf is required, or approvals.single_query_mode must be set to approve in config.yaml.

## Facts
- Command blocked: dangerous recursive delete flagged; single-query run (-q) started by a Hermes turn, no user present to approve
- Blocked segment: rm -rf out out-live inside a chained terminal command
- Command intended to edit config.yaml: disable web-lightburn-blog (enabled: true to false) and add offline-heuristic notes
- Command chain also ran opportunity_scanner twice, parsed JSON reports, and ran unittest discover
- Suggested fix: set approvals.single_query_mode: approve in config.yaml to allow dangerous commands in single-query mode
- Tool: terminal; exit_code: -1; duration_ms: 370; status: blocked/error
- Task ID: 1d1e6b0e-189c-44e8-abfb-9ef02c38bf0a; Turn ID: local-f515907c2521c524b605dae0a877cb465d625d7815e2c29ca9b5a7a2a0376a0c

## Concepts
- recursive delete blocking
- single-query mode approval
- config.yaml source toggle
- Hermes turn safety policy

## Files
- `config.yaml`
- `out/`
- `out-live/`
- `tests/`

_Importance: 5 · Confidence: 1_
