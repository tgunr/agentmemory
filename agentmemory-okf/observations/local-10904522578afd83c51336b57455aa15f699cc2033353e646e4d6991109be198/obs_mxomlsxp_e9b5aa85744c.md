---
type: discovery
title: Analysis of mirror-okf.sh script
description: Understanding the AgentMemory to OKF bundle mirroring process
resource: agentmemory://observation/obs_mxomlsxp_e9b5aa85744c
tags: ["KV store", "AgentMemory", "OKF bundle", "data mirroring", "adaptive paging", "discovery"]
timestamp: 2026-12-15T11:36:24.253767+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 6
confidence: 1
---
# Summary

I analyzed the `mirror-okf.sh` bash script to understand how AgentMemory data is exported and mirrored into the OKF bundle. The script uses a two-tiered approach: a fast direct file-system read of the binary KV store, and a slower HTTP fallback with adaptive paging.

## Facts
- The script `mirror-okf.sh` runs nightly via Hermes cron on `mini.local`.
- Primary export method: Direct reading of the `iii` file-based KV store at `~/data/agentmemory/data/state_store.db/mem%3A<scope>.bin`.
- Secondary/Fallback method: HTTP GET `/agentmemory/export` with paging and adaptive chunking for 413 errors.
- The corpus is streamed to `pve.local` via SMB to avoid high latency costs of building the bundle on `mini.local`.
- AgentMemory version 0.9.33 is the target version being used.

## Concepts
- KV store
- AgentMemory
- OKF bundle
- data mirroring
- adaptive paging

## Files
- `mirror-okf.sh`

_Importance: 6 · Confidence: 1_
