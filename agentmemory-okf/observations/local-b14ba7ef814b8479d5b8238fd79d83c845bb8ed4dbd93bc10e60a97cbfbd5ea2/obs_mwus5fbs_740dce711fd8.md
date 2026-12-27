---
type: FileRead
title: AgentMemory compression tuning reference (local Ollama)
description: references/compression-tuning.md from agentmemory-hermes-integration skill
resource: agentmemory://observation/obs_mwus5fbs_740dce711fd8
tags: ["AgentMemory compression", "Ollama local LLM", "OpenAI-compatible endpoint", "AGENTMEMORY_AUTO_COMPRESS", "embedding dimensions", "fileread"]
timestamp: 2026-11-24T14:18:32.536337+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 6
confidence: 1
---
# Summary

Read the compression-tuning reference for agentmemory-hermes-integration. It documents that the AgentMemory UI banner is informational, the real performance problem is a slow remote OpenAI-compatible endpoint, and the recommended fix is switching OPENAI_BASE_URL to local Ollama for both chat and embeddings, with Terminal.app-only .env edits and LaunchAgent reload.

## Facts
- UI banner "Set AGENTMEMORY_AUTO_COMPRESS=true and provide an LLM key." is a nag, not an error; synthetic (zero-LLM) compression still works for search/indexing.
- OPENAI_API_KEY is already set and active in ~/.agentmemory/.env (line 189, uncommented); graph extraction uses it.
- Banner fires because AGENTMEMORY_AUTO_COMPRESS toggle is off; compression specifically requires an LLM.
- Root cause of slow/timing-out compression: OPENAI_BASE_URL points at slow/flaky remote endpoint → "OpenAI API request timed out after 60000ms".
- Fix is to point OPENAI_BASE_URL to local Ollama http://127.0.0.1:11434/v1 (OpenAI-compatible); qwen3:latest chat ~3.2s vs 60s remote.
- Ollama embeddings via qwen3-embedding:latest provide 4096 dims; Ollama delivers chat + embeddings in one endpoint.
- .env is write-guarded; edits must be done in Terminal.app, not from chat; backup via .env.bak and reload LaunchAgent plist after.
- Apple Foundation Models unsuitable: no HTTP server, no embeddings, small context window.

## Concepts
- AgentMemory compression
- Ollama local LLM
- OpenAI-compatible endpoint
- AGENTMEMORY_AUTO_COMPRESS
- embedding dimensions

## Files
- `references/compression-tuning.md`
- `~/.agentmemory/.env`
- `~/Library/LaunchAgents/com.github.agentmemory.plist`

_Importance: 6 · Confidence: 1_
