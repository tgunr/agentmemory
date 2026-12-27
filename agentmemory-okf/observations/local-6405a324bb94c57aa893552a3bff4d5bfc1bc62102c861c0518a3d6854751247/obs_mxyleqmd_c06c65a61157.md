---
type: CommandRun
title: himalaya email search JSON parse failed
description: Terminal command piping himalaya output into python json.load failed with empty stdin
resource: agentmemory://observation/obs_mxyleqmd_c06c65a61157
tags: ["himalaya", "email search", "JSON parsing", "pipe exit code masking", "terminal command", "commandrun"]
timestamp: 2026-12-22T11:00:36.805093+00:00
source: agentmemory
session_id: local-6405a324bb94c57aa893552a3bff4d5bfc1bc62102c861c0518a3d6854751247
importance: 5
confidence: 1
---
# Summary

A himalaya email search command was piped through python3 to parse JSON output, but json.load received empty stdin and raised JSONDecodeError. The pipeline exit_code of 0 is misleading because it reflects head, not the failed python step. Per the hint, the command should be re-run without piping to see the real error/output.

## Facts
- Tool: terminal, task_id: cron:4146a8cc1cca:333790e25f20450f9f6f1f9408f192cf
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail after 2026-12-19 -o json 2>/dev/null | python3 -c json parsing script | head -80
- Error: json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0) — empty stdin
- Reported exit_code: 0, but hint states exit code belongs to last pipeline command (head), not the failing command
- duration_ms: 1250, is_error: false in wrapper but actual run failed
- himalaya is at /opt/homebrew/bin/himalaya, Python at /Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64

## Concepts
- himalaya
- email search
- JSON parsing
- pipe exit code masking
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
