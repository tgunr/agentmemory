---
type: CommandRun
title: Agent Memory Environment Variables and Files
description: Reading environment variables and listing agent memory files
resource: agentmemory://observation/obs_mwtep0o3_75b6bdf9dd73
tags: ["commandrun"]
timestamp: 2026-11-23T15:14:05.818130+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 0.85
---
# Summary

The command read environmental variables for agent memory configuration, retrieved AGENTMEMORY_SECRET, and listed data directory contents, including database files. This confirms the agent's current configuration and storage state.

## Facts
- Command executed: cat /Users/davec/.agentmemory/.env | grep -E 'AGENTMEMORY_DATA_DIR|AGENTMEMORY_URL|AGENTMEMORY_SECRET' | head -5; echo \"---data dir---\"; ls -la /Users/davec/data/agentmemory/ 2>/dev/null | head -20
- Output included environment variables AGENTMEMORY_DATA_DIR, AGENTMEMORY_URL, and AGENTMEMORY_SECRET
- Files listed: agentmemory.db, state_store.db in /Users/davec/data/agentmemory

## Files
- `/Users/davec/data/agentmemory`

_Importance: 4 · Confidence: 0.85_
