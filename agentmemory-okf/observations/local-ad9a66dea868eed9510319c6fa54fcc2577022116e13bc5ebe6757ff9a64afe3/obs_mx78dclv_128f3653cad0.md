---
type: Search
title: SubQ AI API and OpenCode Integration Research
description: Searching for SubQ Savant API details and OpenCode configuration
resource: agentmemory://observation/obs_mx78dclv_128f3653cad0
tags: ["OpenAI-compatible API", "OpenCode configuration", "Chat Completions API", "Context window", "Function calling", "subq-savant", "search"]
timestamp: 2026-12-03T07:25:50.227780+00:00
source: agentmemory
session_id: local-ad9a66dea868eed9510319c6fa54fcc2577022116e13bc5ebe6757ff9a64afe3
importance: 6
confidence: 1
---
# Summary

The search successfully retrieved documentation for integrating SubQ Savant models into coding agents. Key details include the OpenAI-compatible endpoint, specific configuration steps for OpenCode using `opencode.jsonc`, and the massive 4M token context window capability.

## Facts
- SubQ Savant uses an OpenAI-compatible Chat Completions API at `https://api.subq.ai/v1`
- Model ID for Savant is `subq-savant-latest`
- SubQ Savant supports up to 4M tokens of context
- OpenCode integration requires adding the provider to `opencode.jsonc` (project root or `~/.config/opencode/opencode.jsonc`)
- OpenCode configuration requires setting `SUBQ_API_KEY` as an environment variable
- SubQ offers two model families: SubQ Snap (Decisions API) and SubQ Savant (Chat Completions/Responses API)

## Concepts
- OpenAI-compatible API
- OpenCode configuration
- Chat Completions API
- Context window
- Function calling
- subq-savant

## Files
- `opencode.jsonc`
- `~/.config/opencode/opencode.jsonc`
- `chatLanguageModels.json`

_Importance: 6 · Confidence: 1_
