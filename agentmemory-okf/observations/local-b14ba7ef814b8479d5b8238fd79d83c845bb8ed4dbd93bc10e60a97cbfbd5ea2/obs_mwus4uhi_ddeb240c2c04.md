---
type: file_edit
title: Documented Kilo model empty-output risk for compression
description: Added validation caveat to agentmemory Hermes integration skill
resource: agentmemory://observation/obs_mwus4uhi_ddeb240c2c04
tags: ["agentmemory compression", "LLM gateway connectivity check", "model empty content", "reasoning model token budget", "SKILL.md documentation", "file_edit"]
timestamp: 2026-11-24T14:18:05.526653+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A patch to the agentmemory-hermes-integration SKILL.md added a caveat about model gateway availability checks. The documented workflow now requires a real chat completion test to distinguish connectivity from empty model output, especially for reasoning models. This improves compression reliability guidance by preventing reliance on a misleading 200 response.

## Facts
- Patched /Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md with a warning about verifying Kilo model output before relying on it for compression.
- The patch states that a 200 from GET /api/gateway/v1/models only proves connectivity/auth; a model can accept connections but return empty content.
- It instructs testing with a real POST /chat/completions and confirming non-empty content before using a Kilo model for compression.
- It warns that reasoning models such as nemotron-3.5-super-vl:free can spend their token budget on reasoning and return empty.
- The adjacent existing guidance says /health compression metrics are lifetime cumulative and /tmp/agentmemory.stderr.log provides real-time success/fail via Observation compressed or Failed to parse compression XML.

## Concepts
- agentmemory compression
- LLM gateway connectivity check
- model empty content
- reasoning model token budget
- SKILL.md documentation

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`

_Importance: 5 · Confidence: 1_
