---
type: CommandRun
title: Scan leaked Hugging Face tokens
description: Verifying validity of tokens found in agent memory
resource: agentmemory://observation/obs_mxouqrfo_727e4f7201bd
tags: ["credential scanning", "Hugging Face API", "token validation", "secret leakage", "commandrun"]
timestamp: 2026-12-15T15:24:12.516767+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 6
confidence: 1
---
# Summary

The agent ran a shell script to grep for leaked tokens in the memory directory and validate them against the Hugging Face API. Both identified tokens (Flux and Mistral) were found to be expired via 401 Unauthorized responses.

## Facts
- Scanned directory /tmp/am-scrub/agentmemory for tokens listed in /tmp/hf-leaked.tokens
- Token#0 (Flux): HTTP 401 (Expired)
- Token#1 (Mistral): HTTP 401 (Expired)

## Concepts
- credential scanning
- Hugging Face API
- token validation
- secret leakage

## Files
- `/tmp/am-scrub/agentmemory`
- `/tmp/hf-leaked.tokens`

_Importance: 6 · Confidence: 1_
