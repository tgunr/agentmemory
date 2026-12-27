---
type: file_edit
title: Documented kilo-auto/free compression model caveat
description: Patch to AgentMemory Hermes integration skill
resource: agentmemory://observation/obs_mwus4g55_55fc652fe63a
tags: ["AgentMemory compression", "compression XML parsing", "model routing", "local Ollama", "file_edit"]
timestamp: 2026-11-24T14:17:46.937174+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

A patch added a warning to the AgentMemory Hermes integration skill compression model-selection section. The new entry documents that kilo-auto/free can return HTTP 200 yet still produce unusable compression because a reasoning model exhausts its token budget. The edit clarifies which models to avoid and preserves notes on reliable local Ollama alternatives.

## Facts
- Patched /Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md to add a bullet under model selection for compression after the kilo-auto/efficient entry.
- The new bullet says kilo-auto/free returns HTTP 200 but routes to a reasoning model such as nemotron-3.5-super-vl:free, which exhausts its token budget on reasoning and returns empty content, so compression produces nothing usable despite a successful gateway call; do not use it for compression.
- The surrounding documentation notes kilo-auto/small fails with Failed to parse compression XML because upstream small models do not emit the expected structured XML; kilo-auto/efficient works for compression but requires a paid Kilo account.
- Local Ollama guidance includes qwen3:1.7b working cleanly with qualityScore 75-100 and retried false, with occasional 120s timeouts on large batches; qwen3:14b is high quality but slow at 60-120s per inference and blocks Ollama HTTP port 11434 during inference; llama3.2:3b has about a 53% failure rate at about 29.7s average latency with 120s timeouts.

## Concepts
- AgentMemory compression
- compression XML parsing
- model routing
- local Ollama

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`

_Importance: 4 · Confidence: 1_
