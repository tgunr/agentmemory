---
type: Observation
title: Update agentmemory-hermes-integration documentation
description: Adding troubleshooting and configuration details for Kilo gateway and compression
resource: agentmemory://observation/obs_mwtcr41u_a796f9355f4a
tags: ["XML parsing errors", "Environment variable configuration", "Process management", "Model selection for structured output", "observation"]
timestamp: 2026-11-23T14:19:44.297976+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 6
confidence: 1
---
# Summary

The documentation for agentmemory-hermes-integration was patched to include critical troubleshooting steps. It details why certain models fail compression, how to correctly configure the Kilo gateway via .env, and how to resolve worker corruption issues.

## Facts
- kilo-auto/small fails compression because its XML output is rejected by AgentMemory's parser.
- kilo-auto/efficient is the recommended paid alternative for valid XML compression.
- OPENAI_BASE_URL must include the /v1 suffix for Kilo gateway compatibility.
- Running multiple node dist/index.mjs workers causes function-registry corruption.
- Compression errors can be monitored in /tmp/agentmemory.stderr.log.

## Concepts
- XML parsing errors
- Environment variable configuration
- Process management
- Model selection for structured output

## Files
- `~/.agentmemory/.env`
- `/tmp/agentmemory.stderr.log`

_Importance: 6 · Confidence: 1_
