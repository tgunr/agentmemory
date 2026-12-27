---
type: CommandRun
title: himalaya CLI command fails due to invalid -o flag
description: Terminal command executed as part of cron task
resource: agentmemory://observation/obs_mxxceeap_3cfe736f0979
tags: ["terminal command execution", "CLI argument parsing", "himalaya email client", "commandrun"]
timestamp: 2026-12-21T14:00:38.113097+00:00
source: agentmemory
session_id: local-20b4b6f128ccbfa3201ace029180b7216f531a7b177987ba9c34fa516b0d7b72
importance: 3
confidence: 1
---
# Summary

A terminal command using the himalaya email CLI failed with exit code 2 because the -o flag is not recognized by the himalaya binary. The user intended to list email envelopes in JSON format but received a usage error instead, indicating the CLI argument syntax was incorrect for this version of himalaya.

## Facts
- Command executed: himalaya -o json envelope list -a default -s 20 after 2026-12-18
- Error message: error: unexpected argument '-o' found
- Exit code: 2
- Duration: 101ms
- Task ID: cron:a9b330e497a5:bbae22f4e2a140f19def2ee6d09a9e67
- Tool name: terminal

## Concepts
- terminal command execution
- CLI argument parsing
- himalaya email client

_Importance: 3 · Confidence: 1_
