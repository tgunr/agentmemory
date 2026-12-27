---
type: CommandRun
title: Compared live vs stale agent memory data directories
description: Terminal inspection of /opt/mcp/agentmemory/data and related paths
resource: agentmemory://observation/obs_mxu50u8f_2eeba3586875
tags: ["agent memory data directory", "state_store.db", "live vs stale data comparison", "commandrun"]
timestamp: 2026-12-19T08:10:49.743793+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to compare the live agent memory data directory against a stale copy and check $HOME/data. The live directory is significantly larger (316M vs 15K) and contains active binary memory files, while the stale copy is nearly empty and root-owned. Discovered that /home/davec/data symlinks to /alpha/data.

## Facts
- Live data at /opt/mcp/agentmemory/data is 316M, stale data at /Users/davec/data/agentmemory/data is 15K
- Live directory contains compose, compose-state, observability, state_store.db (dir), and stream_store subdirectories
- state_store.db is a directory, not a regular file, in both live and stale locations
- /home/davec/data is a symlink to /alpha/data
- Stale data is owned by root and dated Nov 5; live data is owned by davec:dialout and dated Dec 19
- Command completed successfully with exit_code 0

## Concepts
- agent memory data directory
- state_store.db
- live vs stale data comparison

## Files
- `/opt/mcp/agentmemory/data`
- `/Users/davec/data/agentmemory/data`
- `/home/davec/data`

_Importance: 5 · Confidence: 1_
