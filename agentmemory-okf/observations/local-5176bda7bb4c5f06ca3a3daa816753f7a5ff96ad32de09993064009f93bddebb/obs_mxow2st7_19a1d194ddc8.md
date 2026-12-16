---
type: Observation
title: Security Incident: Exposed Hugging Face Tokens
description: Cronjob report from important-mail monitor
resource: agentmemory://observation/obs_mxow2st7_19a1d194ddc8
tags: ["secret exposure", "token rotation", "security incident response", "GitGuardian", "Hugging Face tokens", "observation"]
timestamp: 2026-12-15T16:01:33.787635+00:00
source: agentmemory
session_id: local-5176bda7bb4c5f06ca3a3daa816753f7a5ff96ad32de09993064009f93bddebb
importance: 9
confidence: 1
---
# Summary

A cronjob monitored email accounts and identified a critical security incident where Hugging Face tokens were leaked in a Git repository. Immediate actions include verifying token revocation, generating new tokens, and auditing the exposed observation file for further secrets.

## Facts
- Two Hugging Face tokens (Flux and Mistral) were exposed in commit 90ffdf6 of repo `tgunr/agentmemory`.
- Exposed file: `agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`
- GitGuardian and Hugging Face both issued security alerts regarding this exposure.
- Tokens have auto-expired, but rotation and audit are required.

## Concepts
- secret exposure
- token rotation
- security incident response
- GitGuardian
- Hugging Face tokens

## Files
- `tgunr/agentmemory/agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`

_Importance: 9 · Confidence: 1_
