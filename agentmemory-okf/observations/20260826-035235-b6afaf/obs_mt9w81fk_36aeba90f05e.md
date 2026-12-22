---
type: CommandRun
title: List development skills via skills_list
description: Returned 2 skills: ollama-keepalive and xcode-local-acp
resource: agentmemory://observation/obs_mt9w81fk_36aeba90f05e
tags: ["Ollama", "ACP agent", "Xcode", "skills_list", "commandrun"]
timestamp: 2026-08-26T09:30:16.254723+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

The skills_list tool was called with the development category and returned two available skills. ollama-keepalive addresses Ollama model cold-load stalls and VRAM residency, including handling for a non-standard Ollama setup on the davec machine. xcode-local-acp provides a local Ollama-backed ACP agent to replace Xcode's Codex agent and resolve Kilo/OpenCode authentication dialog issues.

## Facts
- Tool skills_list invoked with category "development"
- Returned success true with 2 skills in the development category
- ollama-keepalive keeps Ollama models resident in VRAM and fixes cold-load stalls (30-90s hangs)
- ollama-keepalive covers davec machine's non-standard Ollama setup: mounted volume models, custom launch script, Ollama.app electron daemon competing for port 11434
- xcode-local-acp replaces Xcode 27's "Get Codex" coding agent with a free local ACP agent backed by Ollama
- xcode-local-acp explains Kilo/OpenCode auth failures (hard-coded gateway authMethods) and provides an auth-free ACP server wrapping Ollama

## Concepts
- Ollama
- ACP agent
- Xcode
- skills_list

_Importance: 3 · Confidence: 1_
