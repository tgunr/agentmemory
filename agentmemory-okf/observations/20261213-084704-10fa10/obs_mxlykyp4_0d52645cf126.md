---
type: CommandRun
title: GitHub CLI authentication failure
description: Attempted to list releases for NousResearch/hermes-agent
resource: agentmemory://observation/obs_mxlykyp4_0d52645cf126
tags: ["GitHub CLI authentication", "gh CLI", "401 Unauthorized", "commandrun"]
timestamp: 2026-12-13T14:48:21.928309+00:00
source: agentmemory
session_id: 20261213_084704_10fa10
importance: 3
confidence: 1
---
# Summary

The agent attempted to list the latest releases for the hermes-agent repository using the GitHub CLI. The command failed because the environment is not authenticated with GitHub.

## Facts
- Command executed: gh release list --repo NousResearch/hermes-agent --limit 10
- Resulted in a 401 Unauthorized error from GitHub API
- Error message: "Requires authentication"

## Concepts
- GitHub CLI authentication
- gh CLI
- 401 Unauthorized

_Importance: 3 · Confidence: 1_
