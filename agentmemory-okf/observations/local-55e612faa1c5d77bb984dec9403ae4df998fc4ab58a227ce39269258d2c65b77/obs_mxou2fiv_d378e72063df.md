---
type: discovery
title: Security alert: Hugging Face token expired
description: Email read via terminal using himalaya
resource: agentmemory://observation/obs_mxou2fiv_d378e72063df
tags: ["security alert", "token expiration", "credential leak", "Hugging Face", "discovery"]
timestamp: 2026-12-15T15:05:17.335946+00:00
source: agentmemory
session_id: local-55e612faa1c5d77bb984dec9403ae4df998fc4ab58a227ce39269258d2c65b77
importance: 8
confidence: 1
---
# Summary

The user read a security notification from Hugging Face indicating that a "read" role token named "Flux" was automatically expired because it was publicly exposed in a GitHub repository. This requires immediate token rotation to restore functionality.

## Facts
- Hugging Face invalidated a token labeled "Flux" with role "read".
- The token was leaked via a public GitHub URL: https://github.com/tgunr/agentmemory/blob/90ffdf650c57c1d5c2f51a1c11ff921c5dbb09f6/agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md
- User needs to refresh the token at https://hf.co/settings/tokens

## Concepts
- security alert
- token expiration
- credential leak
- Hugging Face

## Files
- `agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`

_Importance: 8 · Confidence: 1_
