---
type: CommandRun
title: Search spillover file for auxiliary model troubleshooting
description: execute_code searched a Hermes cache file for auxiliary/cheap model configuration details
resource: agentmemory://observation/obs_mufm5t1g_40e9bd5a23da
tags: ["Hermes auxiliary tasks", "auto provider backend lookup", "OpenRouter API key", "Google API key", "hermes config set auxiliary.vision.provider", "hermes config set auxiliary.vision.model", "spillover cache search", "commandrun"]
timestamp: 2026-09-24T14:14:55.298365+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 2
confidence: 1
---
# Summary

execute_code searched a Hermes spillover cache file for auxiliary-model mentions and found a documentation troubleshooting section. It explains silent failures of auxiliary vision, compression, and session_search tasks when the auto provider has no backend, with API-key or per-task provider fixes. This is useful for diagnosing Hermes auxiliary model configuration.

## Facts
- The code read /Users/davec/.hermes/cache/spillover/call-d7cb462a-c94a-4754-b935-04cb43c90c1a.txt and searched lowercased text for aux, aux model, aux models, auxiliary model, submodel, classifier model, and cheap model, printing 300 characters before and 1800 after each first match.
- The match surfaced a Hermes documentation section titled Auxiliary models not working: if auxiliary tasks such as vision, compression, and session_search fail silently, the auto provider cannot find a backend.
- The documented fix is to set OPENROUTER_API_KEY or GOOGLE_API_KEY, or explicitly configure each auxiliary task, for example with hermes config set auxiliary.vision.provider <your_provider> and hermes config set auxiliary.vision.model <model_name>.

## Concepts
- Hermes auxiliary tasks
- auto provider backend lookup
- OpenRouter API key
- Google API key
- hermes config set auxiliary.vision.provider
- hermes config set auxiliary.vision.model
- spillover cache search

## Files
- `/Users/davec/.hermes/cache/spillover/call-d7cb462a-c94a-4754-b935-04cb43c90c1a.txt`

_Importance: 2 · Confidence: 1_
