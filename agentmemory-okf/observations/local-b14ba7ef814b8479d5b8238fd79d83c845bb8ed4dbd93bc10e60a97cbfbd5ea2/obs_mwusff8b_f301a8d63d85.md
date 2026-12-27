---
type: FileRead
title: AgentMemory compression tuning reference doc
description: Local Ollama fix for slow/flaky remote OpenAI endpoint causing compression timeouts
resource: agentmemory://observation/obs_mwusff8b_f301a8d63d85
tags: ["AgentMemory compression tuning", "local Ollama OpenAI-compatible endpoint", "timeout remediation", "embedding dimensions 4096", "fileread"]
timestamp: 2026-11-24T14:26:18.971844+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

Read the compression-tuning reference covering why the AgentMemory UI banner appears and the recommended local-Ollama remediation. The doc traces slow compression to a flaky remote OpenAI-compatible endpoint and prescribes switching .env to local Ollama, with backup/rollback/verify steps and an explanation of why Apple Foundation Models are unsuitable.

## Facts
- UI banner "Set AGENTMEMORY_AUTO_COMPRESS=true and provide an LLM key." is a nag, not an error; system works on synthetic compression
- OPENAI_API_KEY already set and active in ~/.agentmemory/.env line 189; graph extraction uses it
- OPENAI_BASE_URL points at slow/flaky remote endpoint causing 60000ms OpenAI API timeouts on graph/compression calls
- Flipping AGENTMEMORY_AUTO_COMPRESS=true on same remote endpoint reintroduces ~19s latency / ~6% failure; fix endpoint, don't just flip flag
- Local Ollama at http://127.0.0.1:11434/v1 (OpenAI-compatible): chat qwen3:latest ~3.2s; embeddings qwen3-embedding:latest 4096 dims
- .env is write-guarded; editing commands must run in Terminal.app, not chat
- One-liner backs up .env, sed-updates OPENAI_BASE_URL/MODEL/EMBEDDING_MODEL/EMBEDDING_DIMENSIONS/AUTO_COMPRESS, then reloads launchd plist
- Rollback: restore .env.bak and reload plist; verify via pgrep, grep, curl Ollama /api/tags
- Apple Foundation Models unsuitable: no HTTP server, no embeddings, small context window

## Concepts
- AgentMemory compression tuning
- local Ollama OpenAI-compatible endpoint
- timeout remediation
- embedding dimensions 4096

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/references/compression-tuning.md`

_Importance: 5 · Confidence: 1_
