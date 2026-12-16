---
type: discovery
title: Hugging Face security alert: token expired
description: Email retrieved via terminal using himalaya
resource: agentmemory://observation/obs_mxp0esac_098bcd9d6129
tags: ["security alert", "token expiration", "credential leak", "Hugging Face", "discovery"]
timestamp: 2026-12-15T18:02:51.444127+00:00
source: agentmemory
session_id: local-2760f0cd5ddac39db74f8ad383f91712a20bb31b48276d915bb33e3495deb8fe
importance: 8
confidence: 1
---
# Summary

The agent retrieved a security notification from Hugging Face via the terminal. The email indicates that a Mistral read token was invalidated because it was found publicly visible in a GitHub observation file.

## Facts
- A Hugging Face token labeled "Mistral" with "read" role was automatically expired.
- The token was exposed publicly in a GitHub repository at: https://github.com/tgunr/agentmemory/blob/90ffdf650c57c1d5c2f51a1c11ff921c5dbb09f6/agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md
- The user is advised to refresh the token at hf.co/settings/tokens.

## Concepts
- security alert
- token expiration
- credential leak
- Hugging Face

## Files
- `agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`

_Importance: 8 · Confidence: 1_
