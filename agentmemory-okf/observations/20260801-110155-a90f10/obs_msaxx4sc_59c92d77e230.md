---
type: discovery
title: Hermes custom provider registration recipe
description: local-model-providers skill viewed from references/hermes-custom-provider-recipe.md
resource: agentmemory://observation/obs_msaxx4sc_59c92d77e230
tags: ["Hermes custom provider registration", "profile-aware configuration", "OpenAI-compatible local LLM server", "64K context window requirement", "launchd persistent service", "discovery"]
timestamp: 2026-08-01T22:25:50.453970+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

Viewed the local-model-providers skill document, a concrete re-runnable recipe for registering OpenAI-compatible local servers (llama.cpp, vLLM, Ollama, Apple FM) as Hermes providers under a named profile. It covers profile-aware config paths, write-guarded profile config requiring the hermes CLI, the mandatory 64K context window floor, Ollama GGUF symlinking, launchd persistence, and verification via curl and hermes chat. This matters because direct edits to profile config are refused and provider naming/context requirements are non-obvious.

## Facts
- Active Hermes config under a profile lives at ~/.hermes/profiles/<name>/config.yaml; root ~/.hermes/config.yaml is silently ignored
- Profile config is write-guarded; use `hermes config set providers.<name>.<key> <value> --force` instead of direct file edits
- Providers are invoked by bare name (`--provider llamacpp`); `custom:<name>` prefix is rejected as unknown provider
- Hermes enforces a 64,000 token context window minimum; set both server context (llama-server -c 65536) and providers.<name>.context_length to 65536
- Ollama GGUF blobs under ~/.ollama/models/blobs/sha256-* can be symlinked into ~/.cache/llama/ for llama-server without re-downloading
- Persistent server via templates/llamacpp-launchd.plist with launchctl; avoid Apple Llama app's :8080 server, use port 8081 instead
- Hermes strips trailing /v1 from api URL and appends /chat/completions itself

## Concepts
- Hermes custom provider registration
- profile-aware configuration
- OpenAI-compatible local LLM server
- 64K context window requirement
- launchd persistent service

## Files
- `references/hermes-custom-provider-recipe.md`
- `templates/llamacpp-launchd.plist`

_Importance: 5 · Confidence: 1_
