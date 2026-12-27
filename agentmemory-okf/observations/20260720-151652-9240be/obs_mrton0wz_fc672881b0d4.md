---
type: FileRead
title: Read config.ts provider detection logic
description: Lines 40-109 of /Volumes/AI/agentmemory/src/config.ts
resource: agentmemory://observation/obs_mrton0wz_fc672881b0d4
tags: ["环境变量解析", "Environment variable parsing", "LLM provider detection", "配置管理", "Configuration management", "TypeScript type guards", "fileread"]
timestamp: 2026-07-20T20:33:57.337266+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

Read the middle section of config.ts revealing environment variable parsing and multi-provider LLM detection. The file supports OpenAI-compatible endpoints, MiniMax (Anthropic-compatible via raw fetch), Anthropic, Gemini (with GOOGLE_API_KEY fallback), and OpenRouter with cost warnings for premium models. This is core configuration infrastructure for the agentmemory system's LLM routing.

## Facts
- File path: /Volumes/AI/agentmemory/src/config.ts, 454 total lines, 15931 bytes
- Read range: lines 40-109 (offset 40, limit 70), truncated with hint to continue at offset 110
- Comment stripping: inline comments after " #" are removed from env values
- hasRealValue(v): type guard returning true for non-empty trimmed strings
- detectProvider(env) checks providers in order: openai, minimax, anthropic, gemini, openrouter
- OpenAI-compatible providers listed: OpenAI, DeepSeek, SiliconFlow, Azure, vLLM, LM Studio
- MiniMax requires raw fetch to avoid SDK stainless headers
- GOOGLE_API_KEY is treated as GEMINI_API_KEY with a stderr warning
- OpenRouter premium model warning fires for sonnet/opus/gpt-4o/gpt-4-turbo unless suppressed
- Cost heuristic: ~$5/35h for claude-sonnet-4 vs ~$0.46/35h for deepseek-v4-pro on compression workloads

## Concepts
- 环境变量解析
- Environment variable parsing
- LLM provider detection
- 配置管理
- Configuration management
- TypeScript type guards

## Files
- `/Volumes/AI/agentmemory/src/config.ts`

_Importance: 5 · Confidence: 1_
