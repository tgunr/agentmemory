---
type: CommandRun
title: Inspect Hermes provider config and Kilo environment
description: Read ~/.hermes/config.yaml provider section and checked Kilo env vars
resource: agentmemory://observation/obs_mxw0snmi_ee27d0ea2573
tags: ["Hermes config", "provider configuration", "API keys redacted", "commandrun"]
timestamp: 2026-12-20T15:48:01.818289+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 2
confidence: 1
---
# Summary

The command inspected the relevant provider configuration section and confirmed local and remote provider endpoints, default models, and configured model lists. API keys and the Kilo environment value were redacted in the observation.

## Facts
- Command read /Users/davec/.hermes/config.yaml lines 860-900 with API keys redacted.
- Apple FM provider uses http://localhost:8001/v1 with default model system.
- Kilo Code provider uses https://api.kilo.ai/api/gateway with default model kilo-auto/free and four kilo-auto models.
- llama.cpp provider uses http://127.0.0.1:8081/v1 with default model llama3.2:3b and five configured models.
- ollama-launch provider entry begins in the inspected range.
- KILO_API_KEY is set in the environment.

## Concepts
- Hermes config
- provider configuration
- API keys redacted

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
