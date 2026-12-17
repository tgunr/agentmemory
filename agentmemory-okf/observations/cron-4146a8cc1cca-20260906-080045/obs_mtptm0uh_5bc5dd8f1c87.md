---
type: Notification
title: GitHub Personal Access Token Revoked
description: Security alert via Himalaya message
resource: agentmemory://observation/obs_mtptm0uh_5bc5dd8f1c87
tags: ["security breach", "Personal Access Token (PAT)", "credential leakage", "token revocation", "notification"]
timestamp: 2026-09-06T13:01:28.643965+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_080045
importance: 9
confidence: 1
---
# Summary

An automated security alert indicates that a sensitive GitHub Personal Access Token was leaked in a repository commit. The token has been revoked by GitHub, requiring the generation of a new token to restore service.

## Facts
- A GitHub Personal Access Token was detected in a commit.
- The token was found in: https://github.com/tgunr/agentmemory/blob/9b5f26061f76541b6533fa13e4aa795983c26a98/agentmemory-okf/memories/mem_mtj61c1q_26294290dbb8.md
- GitHub has automatically revoked the token to prevent unauthorized access.

## Concepts
- security breach
- Personal Access Token (PAT)
- credential leakage
- token revocation

## Files
- `agentmemory-okf/memories/mem_mtj61c1q_26294290dbb8.md`

_Importance: 9 · Confidence: 1_
