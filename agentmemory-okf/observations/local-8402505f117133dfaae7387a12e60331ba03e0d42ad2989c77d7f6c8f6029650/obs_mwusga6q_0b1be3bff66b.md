---
type: discovery
title: View agent-memory-infrastructure skill documentation
description: skill_view post_tool_call hook, task 0751993e-1776-48ff-8ed9-bb4ad2f6ae6f
resource: agentmemory://observation/obs_mwusga6q_0b1be3bff66b
tags: ["agent-memory-infrastructure", "iii-engine", "launchd", "circuit breaker", "discovery"]
timestamp: 2026-11-24T14:26:59.090335+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

The agent viewed the agent-memory-infrastructure skill via skill_view, retrieving documentation for upgrading AgentMemory, repairing iii-engine incompatibilities, and restarting services via launchd on macOS. The skill covers a 7-step upgrade procedure and operational pitfalls including Node version conflicts, missing state::list_keys registration, circuit breaker behavior, and Kilo model configuration requirements.

## Facts
- Skill name: agent-memory-infrastructure, version 1.0.0, author: Hermes Agent, license: MIT, platform: macos
- Tags: agentmemory, iii-engine, upgrade, launchd; related skill: service-debugging
- Full upgrade procedure is in references/upgrade-procedure.md (7 steps)
- Pitfalls: Node 22 required (Node 26 breaks @iii-dev/helpers); launchd needs absolute PATH; state::list_keys fallback handler required; AGENTMEMORY_LLM_PROVIDER=openai must be set in ~/.agentmemory/.env
- ResilientProvider circuit breaker opens after 3 failures within 60s, stays open 30s, requires service restart to reset
- Kilo model IDs must not carry kilo/ prefix; kilo-auto/small works, kilo-auto/balanced 404s, kilo-auto/efficient is BYOK-blocked
- Restart sequence: launchctl unload, kill iii/worker processes, backup ~/.iii/run, remove PID files, launchctl load, verify pgrep shows both iii and node dist/index.mjs

## Concepts
- agent-memory-infrastructure
- iii-engine
- launchd
- circuit breaker

_Importance: 4 · Confidence: 1_
