---
type: CommandRun
title: AgentMemory health endpoint queried via curl
description: Post-tool-call observation for terminal command checking secret and service health
resource: agentmemory://observation/obs_mxyhcfhe_bc6bf52b2236
tags: ["AgentMemory health check", "service monitoring", "circuit breaker", "function metrics", "worker status", "commandrun"]
timestamp: 2026-12-22T09:06:50.594363+00:00
source: agentmemory
session_id: local-e60408f13282da2669a03d6190cef043dae2dcec42f22fe908dd731a95e39b36
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to verify the AgentMemory secret length and query the local health endpoint. The service responded healthy with a closed circuit breaker, though function metrics show notable failure counts for mem::compress and mem::summarize. Multiple workers including agentmemory, compose, and http are connected and running version 0.25.1 (http at 0.22.7).

## Facts
- Command retrieved AGENTMEMORY_SECRET from ~/.agentmemory/.env; secret length is 64 characters
- curl GET http://127.0.0.1:3111/agentmemory/health returned status ok with JSON body
- Service status: healthy; circuit breaker state closed with 0 failures
- mem::compress: 129120 total calls (56014 success, 73106 failures), avg latency 16645ms
- mem::summarize: 55869 total calls (10611 success, 45258 failures), avg latency 4561ms
- Workers connected: agentmemory (node v0.25.1, 321 functions), compose (rust v0.25.1), configuration (engine v0.25.1), http (rust v0.22.7), iii-engine-functions (engine v0.25.1)
- System: 56 CPU cores at 2.59%, heap used 802MB/907MB, event loop lag 0.105ms, KV latency 2.17ms
- Uptime: 209921 seconds (~2.43 days); task ID cron:9dfd463ca7d0:36e105d1485547f7aa7b56b8a8efa926

## Concepts
- AgentMemory health check
- service monitoring
- circuit breaker
- function metrics
- worker status

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
