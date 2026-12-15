---
type: CommandRun
title: Inspect GitKraken Application Logs
description: Tail last 200 lines of GitKraken logs
resource: agentmemory://observation/obs_mxolv9wf_5b9dd7f73a85
tags: ["socket emission error", "cloud assignments", "SSH key verification", "accessTokenMetadata", "commandrun"]
timestamp: 2026-12-15T11:15:46.527028+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 3
confidence: 1
---
# Summary

The user ran a tail command on the GitKraken application logs to diagnose issues. The logs reveal persistent socket emission errors followed by successful authentication and profile setting updates.

## Facts
- Repeated error: "Socket emission error: no socket found to emit" occurring every 5 minutes between 06:00 and 08:20.
- Successful cloud assignment validation and Bitbucket accessTokenMetadata update occurred around 09:46.
- SSH key verification for GitHub and Bitbucket was initiated at 09:46.

## Concepts
- socket emission error
- cloud assignments
- SSH key verification
- accessTokenMetadata

## Files
- `~/.gitkraken/logs/app-2026-12-15.txt`

_Importance: 3 · Confidence: 1_
