---
type: FileRead
title: Inspect mirror-okf.sh and Hermes cron help
description: Reading shell scripts for AgentMemory export and OKF mirroring
resource: agentmemory://observation/obs_mxom1kvn_d4e1f55c7650
tags: ["data mirroring", "paginated API export", "cron job automation", "agentmemory-hooks", "iii state channel", "fileread"]
timestamp: 2026-12-15T11:20:40.691132+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 6
confidence: 1
---
# Summary

The user examined the mirroring script used to sync the AgentMemory service into the OKF bundle. The script implements a chunked export strategy to bypass timeout limits and optimizes performance by performing the heavy merge operation on the local host before streaming to the remote storage.

## Facts
- mirror-okf.sh exports AgentMemory corpus in chunks (size 500) to avoid iii invocation timeouts.
- The script merges JSON chunks into a local temp file and streams the result to pve.local.
- Merging is done locally on mini.local because building on pve.local's ZFS via SMB is too slow (3-4.5h vs 0.2ms/file).
- The script uses a Python snippet to handle paginated POST requests to http://127.0.0.1:3111.
- Authentication uses AGENTMEMORY_SECRET from ~/.agentmemory/.env.

## Concepts
- data mirroring
- paginated API export
- cron job automation
- agentmemory-hooks
- iii state channel

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `~/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 6 · Confidence: 1_
