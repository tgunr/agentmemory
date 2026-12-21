---
type: Error
title: Memory batch write failed: exceeds 4,096 char limit
description: post_tool_call hook for memory tool
resource: agentmemory://observation/obs_mxvyal3e_8f6d214b4ec6
tags: ["memory compression", "character limit", "all-or-nothing batch", "AgentMemory", "error"]
timestamp: 2026-12-20T14:37:59.498189+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

A memory write batch containing one patch and one remove was rejected because applying both would push memory from 4,071/4,096 to 4,168 chars, exceeding the 4,096 char limit. Since the batch is all-or-nothing, none of the changes were applied. At least 72 additional chars must be freed via removes or shortening patches of stale entries before retrying.

## Facts
- Memory usage: 4,071/4,096 chars; operation would need 4,168 chars, exceeding limit by 72+ chars
- Batch is all-or-nothing: no operations applied
- Patch operation: expanded text about INTERACTIVE tab paths, AgentMemory on pve 10.1.2.1:3111, ssh tunnel LaunchAgent com.davec.agentmemory-tunnel, mini local iii engine retired
- Remove operation: delete "Profiles consolidated 2026-12-14: active = default + systems. ollama/worker/ai/cc/designer retired to ~/.hermes/_retired/*."
- Task ID: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14

## Concepts
- memory compression
- character limit
- all-or-nothing batch
- AgentMemory

## Files
- `memory`

_Importance: 5 · Confidence: 1_
