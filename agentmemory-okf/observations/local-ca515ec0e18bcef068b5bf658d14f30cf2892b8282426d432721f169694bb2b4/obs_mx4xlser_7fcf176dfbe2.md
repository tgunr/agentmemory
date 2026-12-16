---
type: discovery
title: Discovery of local-model-providers skill
description: Reviewing configuration documentation for local inference servers
resource: agentmemory://observation/obs_mx4xlser_7fcf176dfbe2
tags: ["local-inference", "OpenAI-compatible API", "Apple Foundation Models", "fm serve", "provider configuration", "discovery"]
timestamp: 2026-12-01T16:48:55.827109+00:00
source: agentmemory
session_id: local-ca515ec0e18bcef068b5bf658d14f30cf2892b8282426d432721f169694bb2b4
importance: 4
confidence: 1
---
# Summary

The agent retrieved documentation for the 'local-model-providers' skill. This provides essential details on how to integrate local inference engines like Apple's 'fm' CLI into the Hermes ecosystem using the 'providers' configuration block.

## Facts
- The 'local-model-providers' skill covers configuring OpenAI-compatible servers (Apple FM, llama.cpp, vLLM) as Hermes providers.
- Apple Foundation Models (AFM 3) can be served via the 'fm serve' command on macOS 27+.
- Hermes configuration for Apple FM requires adding a provider entry in '~/.hermes/config.yaml' under 'providers:'.
- Top-level 'model.base_url' or 'model.api_key' overrides should be avoided as they hijack provider routing.

## Concepts
- local-inference
- OpenAI-compatible API
- Apple Foundation Models
- fm serve
- provider configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
