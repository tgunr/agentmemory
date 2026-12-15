---
type: Search
title: Search documentation for reasoning token usage
description: Grep for reasoning token patterns in website docs
resource: agentmemory://observation/obs_mwfexd1b_8c335717a070
tags: ["reasoning effort", "token consumption", "OpenAI-compatible API", "model overrides", "reasoning tokens", "search"]
timestamp: 2026-11-13T20:11:48.667183+00:00
source: agentmemory
session_id: local-0ec0d3ac224d8adcd6a82eb78de45b58cb58c5fb62230303736c5f898b49d4c5
importance: 5
confidence: 1
---
# Summary

Searched the documentation for mentions of "reasoning tokens" to understand how the agent handles reasoning effort and token consumption. Discovered that default behavior for unset effort is `medium` and identified specific model behaviors like kimi-k3's high token usage at `max`.

## Facts
- kimi-k3 defaults to `max` effort, which is approximately 3x the reasoning tokens and latency of `medium`
- Hermes defaults `reasoning_effort` to `medium` for `chat_completions` if unset, rather than letting the endpoint decide
- Custom endpoints receiving `reasoning_effort` can reject it with HTTP 400 if the level is unsupported
- The `reasoning` object is reserved for specific providers like Nous Portal, OpenRouter, and GitHub Models to avoid HTTP 400 errors on arbitrary servers

## Concepts
- reasoning effort
- token consumption
- OpenAI-compatible API
- model overrides
- reasoning tokens

## Files
- `./user-guide/configuring-models.md`
- `./user-guide/configuration.md`
- `./integrations/providers.md`
- `./developer-guide/micro-compaction.md`

_Importance: 5 · Confidence: 1_
