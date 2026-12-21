---
type: CommandRun
title: Amazon login diagnostic script interrupted
description: Terminal command cancelled with exit code 130 after 6.5 minutes
resource: agentmemory://observation/obs_mxuwqyqu_ae097d3ce906
tags: ["terminal command", "exit code 130", "SIGINT", "Amazon access login diagnostic", "commandrun"]
timestamp: 2026-12-19T21:06:58.278457+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

A Python diagnostic script for Amazon access login was executed in a user virtual environment but was interrupted after approximately 6.5 minutes, producing exit code 130. The command was piped through tail -50 and yielded no diagnostic output before cancellation.

## Facts
- Command: ~/.venvs/amazon-access/bin/python /tmp/amz-login-diag3.py 2>&1 | tail -50
- Duration: 394453 ms (~6.57 minutes)
- Exit code: 130 (SIGINT/interrupt)
- Status: error, is_error: true
- Timeout: 520 seconds
- Tool output: [Command cancelled] [Command interrupted]

## Concepts
- terminal command
- exit code 130
- SIGINT
- Amazon access login diagnostic

## Files
- `/tmp/amz-login-diag3.py`

_Importance: 4 · Confidence: 1_
