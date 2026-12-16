---
type: CommandRun
title: Security Scan for Leaked Tokens
description: Searching agent memory data for sensitive token patterns
resource: agentmemory://observation/obs_mxovlpgp_502610e6198e
tags: ["secret scanning", "data scrubbing", "token leakage", "commandrun"]
timestamp: 2026-12-15T15:48:16.297934+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 5
confidence: 1
---
# Summary

A security scan was performed to identify if any leaked HuggingFace tokens exist within the agent's memory storage. The grep command completed without finding any files containing the sensitive patterns.

## Facts
- Executed grep command to search for patterns from /tmp/hf-leaked.tokens within /tmp/am-scrub/agentmemory/data
- The search target includes state_store and stream_store directories
- The scan returned no matching files (empty output before the completion message)

## Concepts
- secret scanning
- data scrubbing
- token leakage

## Files
- `/tmp/am-scrub/agentmemory/data`
- `/tmp/hf-leaked.tokens`

_Importance: 5 · Confidence: 1_
