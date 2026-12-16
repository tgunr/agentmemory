---
type: decision
title: Security Breach: Leaked HuggingFace Tokens
description: Clarification requested regarding token rotation and repository history scrubbing
resource: agentmemory://observation/obs_mxoupsqk_bfadc70ba46f
tags: ["credential rotation", "git history scrubbing", "secret leakage", "force push", "decision"]
timestamp: 2026-12-15T15:23:27.548019+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 9
confidence: 1
---
# Summary

The agent identified leaked credentials in local environment files and repository history. It prompted the user for instructions on whether to rotate tokens at HuggingFace and whether to perform a force-push to rewrite the Git history on the public fork.

## Facts
- Two HuggingFace tokens leaked: HF_TOKEN in ~/.hermes/.env, kilo configs, and .env backups.
- Scrubbed history is verified locally (token-free) and ready for push.
- Decision required on whether to force-push history rewrite to tgunr/agentmemory fork.

## Concepts
- credential rotation
- git history scrubbing
- secret leakage
- force push

## Files
- `~/.hermes/.env`

_Importance: 9 · Confidence: 1_
