---
type: FileRead
title: Inspect Zed api_compatible.rs for API key env var handling
description: Fetched and grepped the Zed provider implementation for EnvVar and API key logic
resource: agentmemory://observation/obs_mwa4a0eq_9a0f09c53e9f
tags: ["Rust", "API key environment variable", "credentials provider", "API-compatible provider", "fileread"]
timestamp: 2026-11-10T03:14:52.165145+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

The command retrieved Zed's API-compatible provider source and grepped the environment-variable/API-key sections. The relevant pattern derives a provider-specific upper-snake-case API key env var from the provider id and uses it with ApiKeyState and a credentials provider.

## Facts
- Downloaded https://raw.githubusercontent.com/zed-industries/zed/main/crates/language_models/src/provider/api_compatible.rs to /tmp/z_apic.rs; file has 298 lines
- Imports ApiKeyState, EnvVar, CredentialsProvider, and SettingsStore
- ApiCompatibleProviderState stores id, api_key_state, settings, and credentials_provider
- Env var name is generated as format!("{}_API_KEY", id) converted to upper snake case
- ApiKeyState is initialized with SharedString::new(settings.api_url()) and EnvVar::new(api_key_env_var_name)
- set_api_key stores the key via api_key_state.store with the API URL and credentials provider

## Concepts
- Rust
- API key environment variable
- credentials provider
- API-compatible provider

## Files
- `/tmp/z_apic.rs`

_Importance: 5 · Confidence: 1_
