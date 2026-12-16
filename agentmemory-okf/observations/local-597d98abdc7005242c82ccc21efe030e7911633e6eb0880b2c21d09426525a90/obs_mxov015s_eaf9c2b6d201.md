---
type: discovery
title: Security Alert: Expired Hugging Face Token
description: Email read via terminal using himalaya
resource: agentmemory://observation/obs_mxov015s_eaf9c2b6d201
tags: ["token expiration", "credential leak", "security alert", "Hugging Face security", "discovery"]
timestamp: 2026-12-15T15:31:25.024166+00:00
source: agentmemory
session_id: local-597d98abdc7005242c82ccc21efe030e7911633e6eb0880b2c21d09426525a90
importance: 8
confidence: 1
---
# Summary

The user received a security notification from Hugging Face regarding a leaked 'read' token named 'Flux'. The token was invalidated because it was visible in a public GitHub commit/file, posing a security risk.

## Facts
- Hugging Face automatically expired a token labeled "Flux" (role: read).
- The token was leaked publicly in a GitHub repository file.
- Leaked URL: https://github.com/tgunr/agentmemory/blob/90ffdf650c57c1d5c2f51a1c11ff921c5dbb09f6/agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md

## Concepts
- token expiration
- credential leak
- security alert
- Hugging Face security

## Files
- `agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`

_Importance: 8 · Confidence: 1_
