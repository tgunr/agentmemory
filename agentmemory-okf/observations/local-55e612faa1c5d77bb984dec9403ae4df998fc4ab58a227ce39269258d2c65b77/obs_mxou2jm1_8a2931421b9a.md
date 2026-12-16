---
type: discovery
title: Hugging Face security alert: expired token
description: Email read via terminal command
resource: agentmemory://observation/obs_mxou2jm1_8a2931421b9a
tags: ["security alert", "token expiration", "credential leak", "Hugging Face", "discovery"]
timestamp: 2026-12-15T15:05:22.633737+00:00
source: agentmemory
session_id: local-55e612faa1c5d77bb984dec9403ae4df998fc4ab58a227ce39269258d2c65b77
importance: 8
confidence: 1
---
# Summary

The user checked their email via the terminal and discovered a security alert from Hugging Face. A Mistral read token was invalidated because it was exposed in a public GitHub URL within the agentmemory project.

## Facts
- A Hugging Face token labeled "Mistral" with role "read" has been automatically expired.
- The token was publicly visible in a GitHub repository: tgunr/agentmemory.
- The leak occurred in a markdown observation file within the agentmemory repository.

## Concepts
- security alert
- token expiration
- credential leak
- Hugging Face

## Files
- `https://github.com/tgunr/agentmemory/blob/90ffdf650c57c1d5c2f51a1c11ff921c5dbb09f6/agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`

_Importance: 8 · Confidence: 1_
