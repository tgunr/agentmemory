---
type: Search
title: Search for fallback references in model configuration docs
description: Grep across user-guide markdown for fallback/model/provider mentions
resource: agentmemory://observation/obs_mxudie4v_776401ad5800
tags: ["fallback providers", "prompt cache invalidation", "auxiliary tasks", "credential pools", "search"]
timestamp: 2026-12-19T12:08:25.615051+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 4
confidence: 1
---
# Summary

A grep over the user-guide docs surfaced fallback behavior details in configuring-models.md. Key takeaways: model switches and fallbacks invalidate prompt caches, automatic fallbacks keep the stored session's primary labels, auxiliary tasks default to the main model with configurable per-task and top-level fallback chains, and unconfigured providers cause task skips or explicit errors rather than silent provider switching.

## Facts
- Prompt caches are keyed to the serving model; mid-conversation changes (explicit /model switch, automatic fallback, credential-pool rotation) force a full-price re-read of the conversation on the next message.
- Explicit /model switches rewrite the Model:/Provider: line in the system prompt; automatic fallbacks rewrite it only in memory, preserving the primary's labels in the stored session.
- Every auxiliary task defaults to "auto" (main model); on availability/capacity failure it follows auxiliary.<task>.fallback_chain, then the top-level fallback_providers/fallback_model chain.
- Hermes never guesses an unconfigured provider: with a main provider and no fallback declared, the side task is skipped with a warning.
- provider: auto with model: '' uses the main model while still honoring fallback policy.
- When fallback_chain is absent, auto uses top-level fallback_providers; if that is also absent and the main provider cannot serve, the task is skipped with a warning.
- If a provider is assigned to a task but lacks credentials, Hermes tries that task's fallback_chain if configured; otherwise it fails with an error naming the missing env var.

## Concepts
- fallback providers
- prompt cache invalidation
- auxiliary tasks
- credential pools

## Files
- `apps/docs/content/en/user-guide/configuring-models.md`

_Importance: 4 · Confidence: 1_
