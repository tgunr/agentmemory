---
type: discovery
title: AgentMemory System Architecture and Troubleshooting
description: Technical specifications and maintenance procedures for AgentMemory
resource: agentmemory://observation/obs_mwtcr3py_030f1b3fdcc2
tags: ["distributed worker management", "process isolation", "service health monitoring", "XML parsing constraints", "discovery"]
timestamp: 2026-11-23T14:19:43.790040+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 7
confidence: 1
---
# Summary

The AgentMemory system architecture, including ports, worker management, and configuration requirements, has been documented. Crucially, a specific corruption pattern involving multiple workers and the recovery steps to resolve it have been identified.

## Facts
- Services: REST on :3111, Viewer on :3113
- Worker node: dist/index.mjs
- Config: ~/.agentmemory/.env (requires OPENAI_BASE_URL with /v1 for Kilo)
- Failure mode: /agentmemory/health returning 404 indicates engine function-registry corruption due to concurrent workers
- Recovery: kill iii+dist/index.mjs, wait, rm -rf ~/.iii/workers, clear pid files, relaunch
- LLM Compatibility: kilo-auto/small fails XML parsing; use kilo-auto/efficient or local qwen3:1.7b
- Metrics: /health mem::compress metrics are lifetime cumulative; check /tmp/agentmemory.stderr.log for real-time status

## Concepts
- distributed worker management
- process isolation
- service health monitoring
- XML parsing constraints

## Files
- `~/.agentmemory/.env`
- `dist/index.mjs`
- `/tmp/agentmemory.stderr.log`

_Importance: 7 · Confidence: 1_
