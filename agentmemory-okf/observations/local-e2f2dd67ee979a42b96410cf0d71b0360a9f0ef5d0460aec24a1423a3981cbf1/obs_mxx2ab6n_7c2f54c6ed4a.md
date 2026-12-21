---
type: CommandRun
title: Local AgentMemory health and export status check
description: Terminal command probing LaunchAgent plist, /health and /export endpoints on localhost:3111
resource: agentmemory://observation/obs_mxx2ab6n_7c2f54c6ed4a
tags: ["AgentMemory health check", "circuit breaker", "API export endpoint", "LaunchAgent", "Bearer token auth", "commandrun"]
timestamp: 2026-12-21T09:17:31.295794+00:00
source: agentmemory
session_id: local-e2f2dd67ee979a42b96410cf0d71b0360a9f0ef5d0460aec24a1423a3981cbf1
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command checked for a missing AgentMemory LaunchAgent plist and queried the local AgentMemory API on port 3111. The health endpoint showed a closed circuit breaker with function-level failure metrics, while the export endpoint confirmed the sessions collection contains nearly 10k memories and over 56k graph edges. This matters because it surfaces the operational state and data volume of the local memory service.

## Facts
- Command ran for 36934 ms with exit code 0 and no error
- LaunchAgent plist /Users/davec/Library/LaunchAgents/com.github.agentmemory.plist does not exist
- Health endpoint returned circuit breaker state: closed, 1 failure, lastFailureAt 1797844610745
- Function metrics include mem::compress (123712 calls, 71450 failures) and mem::summarize
- Export endpoint for collections=sessions returned totals: 9990 memories, 37311 graphNodes, 56709 graphEdges, 2365 insights, 147 facets
- Authentication used Bearer token from ~/.agentmemory/.env via AGENTMEMORY_SECRET
- Task ID: cron:9dfd463ca7d0:91c2da89e5c341fdb9a332a040d4fa3a; Tool call ID: call-d6ebc306-9ae3-4162-a269-62506e95e1e7

## Concepts
- AgentMemory health check
- circuit breaker
- API export endpoint
- LaunchAgent
- Bearer token auth

## Files
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist`
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
