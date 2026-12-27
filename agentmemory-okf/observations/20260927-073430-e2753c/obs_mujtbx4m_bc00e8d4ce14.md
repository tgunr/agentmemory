---
type: WebFetch
title: Fetched Kilo docs on custom models and settings config
description: Documentation for kilo.jsonc provider/model configuration and config file locations
resource: agentmemory://observation/obs_mujtbx4m_bc00e8d4ce14
tags: ["kilo.jsonc", "custom model configuration", "openai-compatible provider", "environment variable resolution", "config file locations", "webfetch"]
timestamp: 2026-09-27T12:46:42.547201+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

Two Kilo documentation pages were fetched to understand how to configure custom models and settings. The custom-models page documents adding models under provider.<id>.models, the provider_id/model_id key format, and openai-compatible provider setup with baseURL/apiKey. The settings page documents config file resolution order and the trusted-location restriction for {env:VAR} references.

## Facts
- Custom models are added under provider.<provider_id>.models in kilo.jsonc; model key format is provider_id/model_id
- provider_id examples: lmstudio, ollama, openai, anthropic, openai-compatible
- OpenAI-compatible provider config uses options.apiKey, options.baseURL, and models with tool_call and limit.context/output fields
- {env:VAR} and {file:...} references are resolved only in trusted locations: global ~/.config/kilo, KILO_CONFIG/KILO_CONFIG_CONTENT, or org/MDM-managed config
- Project-level kilo.json/opencode.json cannot resolve {env:VAR}; the reference is ignored with a warning, so such providers won't authenticate
- Kilo reads JSONC from global ~/.config/kilo/kilo.jsonc and project kilo.jsonc or .kilo/kilo.jsonc; all clients share these files
- Legacy files (kilo.json, opencode.json, opencode.jsonc, config.json) in the same locations are deep-merged
- Kilo agent has a built-in skill to read/create/update config files and knows the kilo.jsonc schema

## Concepts
- kilo.jsonc
- custom model configuration
- openai-compatible provider
- environment variable resolution
- config file locations

## Files
- `/tmp/kilo-custom.html`
- `/tmp/kilo-settings.html`

_Importance: 4 · Confidence: 1_
