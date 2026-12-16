---
type: Search
title: Search for OKF mirroring logic
description: Searching for 'okf', 'mirror', or 'push' patterns in mirror-okf.sh
resource: agentmemory://observation/obs_mutjiuju_fc9903df464a
tags: ["shell script mirroring", "SSH remote execution", "JSON merging", "AgentMemory", "OKF bundle", "search"]
timestamp: 2026-10-04T08:09:51.399755+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20261004_030009
importance: 5
confidence: 1
---
# Summary

Searched for mirroring and push patterns to understand the AgentMemory to OKF synchronization process. The findings reveal a shell script that prepares a merged JSON file and pushes it to a remote PVE host using a companion remote script.

## Facts
- The script /Volumes/AI/agentmemory-hooks/mirror-okf.sh mirrors local AgentMemory service into the OKF bundle.
- It uses mktemp to create a merged JSON file in /tmp/okf-export-merged-$$.json.
- The script executes a remote script 'mirror-okf-remote.sh' via SSH on a host defined by $PVE.
- The remote script receives the local merged JSON file as an argument.

## Concepts
- shell script mirroring
- SSH remote execution
- JSON merging
- AgentMemory
- OKF bundle

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
