---
type: CommandRun
title: Inspected Provider.getSmallModel minified logic
description: Read /tmp/kilo-strings.txt around the small_model resolution path
resource: agentmemory://observation/obs_mujtsi8y_d473ddb176a9
tags: ["Provider.getSmallModel", "minified JavaScript", "provider model resolution", "experimental.provider.small_model", "commandrun"]
timestamp: 2026-09-27T12:59:36.415761+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

The command inspected minified bundled strings to understand how the small model is selected. The output reveals a provider-resolution chain involving explicit small_model, an experimental small_model event, Azure exclusion, and fallback model lookup.

## Facts
- A Python script searched /tmp/kilo-strings.txt for the substring small_model){let u=aq$(w.small_model) and printed surrounding text.
- Provider.getSmallModel first checks w.small_model and resolves it via aq$ to providerID and modelID, then calls L and handles ProviderModelNotFoundError by succeeding with undefined.
- Without small_model it reads provider config qj.get(O), looks up providers[I], and triggers experimental.provider.small_model with provider qST(M) and model undefined; a returned b.model is converted with ID.make.
- Azure and azure-cognitive-services providers are skipped in this fallback path, followed by an Xu9(I) model lookup and provider-specific defaults including opencode gpt-nano and github-copilot handling.

## Concepts
- Provider.getSmallModel
- minified JavaScript
- provider model resolution
- experimental.provider.small_model

## Files
- `/tmp/kilo-strings.txt`

_Importance: 4 · Confidence: 1_
