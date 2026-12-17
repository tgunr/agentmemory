---
type: Notification
title: GitHub Security Alert: Token Revocation
description: Email notification via himalaya CLI
resource: agentmemory://observation/obs_mtq011fp_4349a1cd8dec
tags: ["security breach", "credential leak", "Personal Access Token", "GitHub security", "notification"]
timestamp: 2026-09-06T16:01:06.939540+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_110002
importance: 9
confidence: 1
---
# Summary

The user received a security notification stating that a GitHub Personal Access Token was leaked within a commit in the agentmemory repository. The token has been revoked by GitHub to prevent unauthorized access.

## Facts
- A GitHub Personal Access Token was found in a commit.
- The leaked token was located in: https://github.com/tgunr/agentmemory/blob/9b5f26061f76541b6533fa13e4aa795983c26a98/agentmemory-okf/memories/mem_mtj61c1q_26294290dbb8.md
- GitHub has automatically revoked the compromised token.

## Concepts
- security breach
- credential leak
- Personal Access Token
- GitHub security

## Files
- `agentmemory-okf/memories/mem_mtj61c1q_26294290dbb8.md`

_Importance: 9 · Confidence: 1_
