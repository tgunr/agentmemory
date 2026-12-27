---
type: CommandRun
title: Python script fails with TypeError parsing email 'from' field
description: python3 /tmp/hermes-verify-inbox.py exited with code 1
resource: agentmemory://observation/obs_mxz8zag7_40a08bfb80a8
tags: ["TypeError", "email parsing", "Python script failure", "commandrun"]
timestamp: 2026-12-22T22:00:26.791599+00:00
source: agentmemory
session_id: local-8e8dfa7eba9082c4515b24dc6b46fcc20f68061486c8b93f415e45fb4464e1bd
importance: 4
confidence: 1
---
# Summary

A terminal command executed python3 /tmp/hermes-verify-inbox.py, which crashed after 1023ms with a TypeError at line 14. The script attempted to index into e["from"][0] expecting a list or dict, but the "from" field was a string, causing the process to exit with code 1.

## Facts
- Command: python3 /tmp/hermes-verify-inbox.py, timeout 300s
- Duration: 1023ms, status: error, exit_code: 1
- Error: TypeError at line 14: string indices must be integers, not 'str'
- Failing line accesses e["from"][0]["name"] or e["from"][0]["email"], implying e["from"] is a string
- task_id: cron:4146a8cc1cca:20d02b91cd674f25988246ce3cd0ce66

## Concepts
- TypeError
- email parsing
- Python script failure

## Files
- `/tmp/hermes-verify-inbox.py`

_Importance: 4 · Confidence: 1_
