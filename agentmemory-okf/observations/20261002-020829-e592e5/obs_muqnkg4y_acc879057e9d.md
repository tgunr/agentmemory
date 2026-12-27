---
type: FileRead
title: Read worker profile config.yaml (Kilo Code provider setup)
description: Local Hermes worker profile configuration file, 20 lines / 512 bytes
resource: agentmemory://observation/obs_muqnkg4y_acc879057e9d
tags: ["Kilo Code gateway API", "model provider configuration", "context window limits", "environment variable for API key", "fileread"]
timestamp: 2026-10-02T07:39:45.967630+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

Read the worker profile configuration to confirm which model and provider the agent uses. It routes all traffic through the Kilo Code gateway API with kilo-auto/efficient as default, and exposes three models with differing context windows. This establishes the runtime model/provider identity for subsequent agent behavior.

## Facts
- Config file is /Users/davec/.hermes/profiles/worker/config.yaml (version 49).
- Default model is kilo-auto/efficient, served via provider "kilocode" with base URL https://api.kilo.ai/api/gateway.
- API key is referenced from environment variable ${KILOCODE_API_KEY} rather than being hard-coded.
- Provider has discover_models: false; models listed: kilo-auto/balanced (1,000,000 ctx), kilo-auto/efficient (1,000,000 ctx), kilo-auto/free (256,000 ctx).
- Top-level ollama_num_ctx is 65536, and the default model section specifies provider: kilocode.

## Concepts
- Kilo Code gateway API
- model provider configuration
- context window limits
- environment variable for API key

## Files
- `/Users/davec/.hermes/profiles/worker/config.yaml`

_Importance: 3 · Confidence: 1_
