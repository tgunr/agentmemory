---
type: discovery
title: Hugging Face security alert: token expired
description: Reading email via terminal using himalaya
resource: agentmemory://observation/obs_mxpef2cc_a16934953bdf
tags: ["token expiration", "secret leakage", "security alert", "Hugging Face token", "discovery"]
timestamp: 2026-12-16T00:34:59.100009+00:00
source: agentmemory
session_id: local-4707b940c12c7547b98446681004925f56459f99f306bf8337f34a6041b4e6a5
importance: 8
confidence: 1
---
# Summary

The user checked their email and discovered a security alert from Hugging Face. A Mistral read-access token was invalidated because it was publicly exposed in a GitHub observation file within the agentmemory repository.

## Facts
- A Hugging Face token labeled "Mistral" with "read" role was automatically expired.
- The token was leaked at a public GitHub URL in the agentmemory repository.
- The leaked URL is: https://github.com/tgunr/agentmemory/blob/90ffdf650c57c1d5c2f51a1c11ff921c5dbb09f6/agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md

## Concepts
- token expiration
- secret leakage
- security alert
- Hugging Face token

## Files
- `agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`

_Importance: 8 · Confidence: 1_
