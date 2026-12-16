---
type: CommandRun
title: Cleanup leaked tokens from configuration and environment files
description: Running a Python script to scrub sensitive tokens
resource: agentmemory://observation/obs_mxowhf91_54cb7399db0b
tags: ["credential scrubbing", "data sanitization", "security remediation", "commandrun"]
timestamp: 2026-12-15T16:12:56.053543+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 8
confidence: 1
---
# Summary

A Python script was executed to find and remove sensitive leaked tokens from multiple configuration, history, and environment files across the user directory. This was done to mitigate the risk of credential exposure in backup and history files.

## Facts
- The script reads tokens from /tmp/hf-leaked.tokens
- Targeted files include .env, .env.bak, .hermes_history, and various .jsonc configs
- Removed 23 occurrences of leaked tokens across 26 files

## Concepts
- credential scrubbing
- data sanitization
- security remediation

## Files
- `/tmp/hf-leaked.tokens`
- `/Users/davec/.hermes/.env`
- `/Users/davec/.config/kilo/kilo.jsonc`

_Importance: 8 · Confidence: 1_
