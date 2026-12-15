---
type: CommandRun
title: Inspect git state of webui repositories
description: Checking versions and branches for standalone and embedded webui
resource: agentmemory://observation/obs_msg4xgoe_c7926c6476a3
tags: ["git branch", "repository synchronization", "standalone vs embedded architecture", "commandrun"]
timestamp: 2026-08-05T13:40:53.281988+00:00
source: agentmemory
session_id: 20260805_083703_22c4bd
importance: 3
confidence: 1
---
# Summary

The command identifies the current git state for both the standalone dashboard and the desktop-embedded webui. This establishes a baseline for version synchronization between the two components.

## Facts
- Standalone dashboard at ~/hermes-webui is on branch 'master' with commit 320789ae
- Desktop-embedded webui at ~/.hermes/hermes-agent/apps/desktop is on branch 'main' with commit 1be70d63
- Standalone version is from 2026-07-31; embedded version is from 2026-08-05

## Concepts
- git branch
- repository synchronization
- standalone vs embedded architecture

## Files
- `~/hermes-webui`
- `~/.hermes/hermes-agent/apps/desktop`

_Importance: 3 · Confidence: 1_
