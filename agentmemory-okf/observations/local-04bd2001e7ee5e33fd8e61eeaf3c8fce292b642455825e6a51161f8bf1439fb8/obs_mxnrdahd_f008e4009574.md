---
type: CommandRun
title: List recent emails using himalaya
description: Searching INBOX for emails after 2026-12-02
resource: agentmemory://observation/obs_mxnrdahd_f008e4009574
tags: ["email CLI", "secret detection", "security incident", "himalaya", "commandrun"]
timestamp: 2026-12-14T21:01:58.993593+00:00
source: agentmemory
session_id: local-04bd2001e7ee5e33fd8e61eeaf3c8fce292b642455825e6a51161f8bf1439fb8
importance: 5
confidence: 1
---
# Summary

The user executed a terminal command to list recent emails. The output reveals several security-related messages, most notably a GitGuardian alert about a secret in 'tgunr/hermes-agent' and a security incident follow-up from Qdrant.

## Facts
- Used 'himalaya' CLI tool to search email envelopes
- Search criteria: INBOX, after 2026-12-02, ordered by date descending
- Identified a high-priority email from GitGuardian Team regarding a secret detection in 'tgunr/hermes-agent' (ID: 368881)
- Identified a security incident notification from Qdrant Team (ID: 368891)

## Concepts
- email CLI
- secret detection
- security incident
- himalaya

_Importance: 5 · Confidence: 1_
