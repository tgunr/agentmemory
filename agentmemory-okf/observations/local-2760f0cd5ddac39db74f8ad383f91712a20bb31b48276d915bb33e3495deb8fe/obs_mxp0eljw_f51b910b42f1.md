---
type: discovery
title: Hugging Face Security Alert: Token Expired
description: Email read via terminal using himalaya
resource: agentmemory://observation/obs_mxp0eljw_f51b910b42f1
tags: ["security alert", "token expiration", "secret leakage", "Hugging Face", "discovery"]
timestamp: 2026-12-15T18:02:42.716249+00:00
source: agentmemory
session_id: local-2760f0cd5ddac39db74f8ad383f91712a20bb31b48276d915bb33e3495deb8fe
importance: 8
confidence: 1
---
# Summary

The agent read a security notification email from Hugging Face. The email confirms that a sensitive access token was invalidated because it was exposed in a public GitHub repository observation file.

## Facts
- A Hugging Face token labeled "Flux" with "read" role was automatically expired.
- The token was leaked publicly at a specific GitHub URL: https://github.com/tgunr/agentmemory/blob/90ffdf650c57c1d5c2f51a1c11ff921c5dbb09f6/agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md
- The recipient of the alert is Dave Carlton.

## Concepts
- security alert
- token expiration
- secret leakage
- Hugging Face

## Files
- `https://github.com/tgunr/agentmemory/blob/90ffdf650c57c1d5c2f51a1c11ff921c5dbb09f6/agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`

_Importance: 8 · Confidence: 1_
