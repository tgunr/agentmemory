---
type: Notification
title: Security Alert: GitHub Personal Access Token Revoked
description: Email notification from GitHub support
resource: agentmemory://observation/obs_mtq5f6dy_5564ddeb743f
tags: ["security breach", "credential leak", "Personal Access Token (PAT)", "token revocation", "notification"]
timestamp: 2026-09-06T18:32:04.624087+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_133020
importance: 9
confidence: 1
---
# Summary

The user received a critical security alert via email indicating that a GitHub Personal Access Token was leaked in a commit within the agentmemory repository. GitHub has already revoked the token to prevent unauthorized access.

## Facts
- A GitHub Personal Access Token was found in a commit.
- The exposed token was located in: https://github.com/tgunr/agentmemory/blob/9b5f26061f76541b6533fa13e4aa795983c26a98/agentmemory-okf/memories/mem_mtj61c1q_26294290dbb8.md
- GitHub has automatically revoked the compromised token.
- The incident was detected via a scan of the repository content.

## Concepts
- security breach
- credential leak
- Personal Access Token (PAT)
- token revocation

## Files
- `agentmemory-okf/memories/mem_mtj61c1q_26294290dbb8.md`

_Importance: 9 · Confidence: 1_
