---
type: discovery
title: Hugging Face Security Alert: Token Expired
description: Email read via himalaya terminal command
resource: agentmemory://observation/obs_mxow331i_ef072ce45e96
tags: ["security alert", "token expiration", "credential leak", "Hugging Face", "discovery"]
timestamp: 2026-12-15T16:01:47.046498+00:00
source: agentmemory
session_id: local-5176bda7bb4c5f06ca3a3daa816753f7a5ff96ad32de09993064009f93bddebb
importance: 8
confidence: 1
---
# Summary

The user retrieved a security alert email via the terminal. The email warns that a Hugging Face API token was invalidated because it was exposed in a public GitHub markdown file.

## Facts
- A Hugging Face token labeled "Flux" with "read" role was automatically expired.
- The token was leaked publicly in a GitHub repository: https://github.com/tgunr/agentmemory/blob/90ffdf650c57c1d5c2f51a1c11ff921c5dbb09f6/agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md
- Security notification sent to davec@mac.com from website+security@huggingface.co

## Concepts
- security alert
- token expiration
- credential leak
- Hugging Face

## Files
- `https://github.com/tgunr/agentmemory/blob/90ffdf650c57c1d5c2f51a1c11ff921c5dbb09f6/agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`

_Importance: 8 · Confidence: 1_
