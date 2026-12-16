---
type: Observation
title: Security Alert: Hugging Face Token Exposure
description: Email triage report via himalaya cli
resource: agentmemory://observation/obs_mxov01nc_cf34984c0e45
tags: ["secret exposure", "token rotation", "GitGuardian", "Hugging Face tokens", "security incident triage", "observation"]
timestamp: 2026-12-15T15:31:25.656872+00:00
source: agentmemory
session_id: local-597d98abdc7005242c82ccc21efe030e7911633e6eb0880b2c21d09426525a90
importance: 9
confidence: 1
---
# Summary

An automated mail monitor detected a critical security incident involving leaked Hugging Face tokens in a git repository. The tokens were found in an observation markdown file, triggering alerts from both GitGuardian and Hugging Face.

## Facts
- Two Hugging Face user access tokens ("Flux" and "Mistral") were exposed in commit 90ffdf6 of repo tgunr/agentmemory
- Exposed file: agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md
- GitGuardian and Hugging Face sent urgent security alerts regarding this exposure
- Tokens have auto-expired, but manual revocation and audit are required

## Concepts
- secret exposure
- token rotation
- GitGuardian
- Hugging Face tokens
- security incident triage

## Files
- `tgunr/agentmemory/agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`

_Importance: 9 · Confidence: 1_
