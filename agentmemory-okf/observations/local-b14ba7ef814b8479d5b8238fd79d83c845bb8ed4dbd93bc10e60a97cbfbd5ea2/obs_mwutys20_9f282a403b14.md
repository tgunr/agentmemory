---
type: CommandRun
title: Agent Memory service status check via localhost API
description: POST tool call to terminal querying http://localhost:3111/agentmemory/status with bearer auth
resource: agentmemory://observation/obs_mwutys20_9f282a403b14
tags: ["Agent Memory status API", "Knowledge graph extraction", "Memory consolidation", "LLM-powered observation compression", "Capture spool", "commandrun"]
timestamp: 2026-11-24T15:09:21.672508+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A terminal command queried the Agent Memory service status endpoint on localhost:3111 using a bearer token read from ~/.agentmemory/.env. The response confirmed the service is healthy with 87 accepted and completed captures, no pending or dead-lettered items, and three LLM-dependent features (knowledge graph extraction, memory consolidation, auto compression) all enabled.

## Facts
- Command used AGENTMEMORY_SECRET from ~/.agentmemory/.env for Bearer authorization
- Service responded with status ok at 2026-11-24T15:09:21.380Z
- Capture inbox: pending 0, dead 0, retrying 0, oldestAcceptedAt null
- Since start: accepted 87, completed 87, deadLettered 0, rejected 0
- Policy: deadMax 1000, dedupRetentionHours 168, eventsMax 100000, inboxMax 10000, maxAttempts 5, retryIntervalMs 10000
- Two spool files configured: /Users/davec/data/agentmemory/capture-spool/local-3111.jsonl and /Users/davec/MCP_Local/agentmemory/data/capture-spool/local-3111.jsonl
- Enabled flags: GRAPH_EXTRACTION_ENABLED (knowledge graph extraction), CONSOLIDATION_ENABLED (memory consolidation), AGENTMEMORY_AUTO_COMPRESS (LLM-powered observation compression)
- Command duration: 17669 ms, no error

## Concepts
- Agent Memory status API
- Knowledge graph extraction
- Memory consolidation
- LLM-powered observation compression
- Capture spool

## Files
- `~/.agentmemory/.env`
- `/Users/davec/data/agentmemory/capture-spool/local-3111.jsonl`
- `/Users/davec/MCP_Local/agentmemory/data/capture-spool/local-3111.jsonl`

_Importance: 5 · Confidence: 1_
