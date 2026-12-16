---
type: discovery
title: Hugging Face Security Alert: Token Expired
description: Email notification via himalaya CLI
resource: agentmemory://observation/obs_mxow36mn_70d819858db2
tags: ["security alert", "token expiration", "secret leakage", "Hugging Face", "credential rotation", "discovery"]
timestamp: 2026-12-15T16:01:51.695595+00:00
source: agentmemory
session_id: local-5176bda7bb4c5f06ca3a3daa816753f7a5ff96ad32de09993064009f93bddebb
importance: 8
confidence: 1
---
# Summary

The user received a security alert via email indicating that a Mistral read-only token was leaked in a public GitHub path and subsequently revoked by Hugging Face. This requires the user to rotate the token and ensure secrets are not committed to version control.

## Facts
- A Hugging Face token labeled "Mistral" with "read" role was automatically expired.
- The token was invalidated because it was publicly visible in a GitHub repository.
- Leaked URL: https://github.com/tgunr/agentmemory/blob/90ffdf650c57c1d5c2f51a1c11ff921c5dbb09f6/agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md

## Concepts
- security alert
- token expiration
- secret leakage
- Hugging Face
- credential rotation

## Files
- `agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`

_Importance: 8 · Confidence: 1_
