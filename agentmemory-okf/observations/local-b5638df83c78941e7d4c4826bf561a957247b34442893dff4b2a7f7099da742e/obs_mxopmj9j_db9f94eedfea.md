---
type: CommandRun
title: Scan git history for leaked Hugging Face tokens
description: Automated audit of observation markdown files
resource: agentmemory://observation/obs_mxopmj9j_db9f94eedfea
tags: ["secret scanning", "git history audit", "credential leakage", "Hugging Face tokens", "commandrun"]
timestamp: 2026-12-15T13:00:57.223475+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 7
confidence: 1
---
# Summary

A python script was executed to traverse the git history of a specific observation file to identify any leaked Hugging Face API tokens. The script successfully identified two tokens and stored them in a temporary file for further investigation.

## Facts
- Target file: agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md
- Found 2 unique Hugging Face tokens (hf_...) in the current HEAD and full history
- Tokens were extracted and saved to /tmp/hf-leaked.tokens with restricted permissions

## Concepts
- secret scanning
- git history audit
- credential leakage
- Hugging Face tokens

## Files
- `agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`
- `/tmp/hf-leaked.tokens`

_Importance: 7 · Confidence: 1_
