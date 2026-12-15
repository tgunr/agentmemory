---
type: Notification
title: GitHub Personal Access Token Revoked
description: Security alert via himalaya message read
resource: agentmemory://observation/obs_mtq4b8qh_83acf47c3f24
tags: ["security breach", "Personal Access Token (PAT)", "secret leakage", "credential revocation", "notification"]
timestamp: 2026-09-06T18:01:01.427455+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_130016
importance: 8
confidence: 1
---
# Summary

A security notification was retrieved indicating that a GitHub Personal Access Token was leaked in a commit within the agentmemory repository. The token is no longer valid and must be regenerated if access is required.

## Facts
- GitHub detected a Personal Access Token (PAT) in a commit.
- The exposed token was found in: https://github.com/tgunr/agentmemory/blob/9b5f26061f76541b6533fa13e4aa795983c26a98/agentmemory-okf/memories/mem_mtj61c1q_26294290dbb8.md
- GitHub has automatically revoked the token to prevent unauthorized access.

## Concepts
- security breach
- Personal Access Token (PAT)
- secret leakage
- credential revocation

## Files
- `agentmemory-okf/memories/mem_mtj61c1q_26294290dbb8.md`

_Importance: 8 · Confidence: 1_
