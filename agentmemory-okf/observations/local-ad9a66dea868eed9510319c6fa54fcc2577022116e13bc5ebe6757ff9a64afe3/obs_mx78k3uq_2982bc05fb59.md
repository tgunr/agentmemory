---
type: file_edit
title: Add SubQ provider to kilo.jsonc
description: Updating AI provider configuration
resource: agentmemory://observation/obs_mx78k3uq_2982bc05fb59
tags: ["AI provider configuration", "OpenAI compatible SDK", "Environment variable authentication", "Context window limits", "file_edit"]
timestamp: 2026-12-03T07:31:05.474970+00:00
source: agentmemory
session_id: local-ad9a66dea868eed9510319c6fa54fcc2577022116e13bc5ebe6757ff9a64afe3
importance: 5
confidence: 1
---
# Summary

The configuration file for Kilo was patched to include the SubQ AI provider. This allows the system to utilize SubQ models with specific context limits and tool-calling capabilities.

## Facts
- Added 'subq' provider using @ai-sdk/openai-compatible
- SubQ base URL is https://api.subq.ai/v1
- SubQ uses environment variable SUBQ_API_KEY for authentication
- Configured models: subq-savant-latest (tool calling enabled, large context) and subq-snap-1.2

## Concepts
- AI provider configuration
- OpenAI compatible SDK
- Environment variable authentication
- Context window limits

## Files
- `/Users/davec/.config/kilo/kilo.jsonc`

_Importance: 5 · Confidence: 1_
