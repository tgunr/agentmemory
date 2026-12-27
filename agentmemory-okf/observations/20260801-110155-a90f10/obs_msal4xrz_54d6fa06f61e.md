---
type: FileRead
title: Read providers.py: resolve_user_provider and resolve_custom_provider
description: hermes_cli/providers.py lines 578-647
resource: agentmemory://observation/obs_msal4xrz_54d6fa06f61e
tags: ["provider resolution", "config.yaml providers", "custom provider slug", "ProviderDef", "fileread"]
timestamp: 2026-08-01T16:27:59.607096+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

Read a section of providers.py covering user-config provider resolution and the start of custom provider resolution. These functions parse provider definitions from config.yaml entries and construct ProviderDef objects, including a self-healing fallback for corrupt "custom" provider state.

## Facts
- resolve_user_provider(name, user_config) resolves a provider from config.yaml providers: section, extracting name/display_name, api/url/base_url, key_env, transport (default openai_chat)
- Returns ProviderDef with source="user-config", auth_type="api_key", is_aggregator=False
- custom_provider_slug(display_name) returns "custom:" + lowercased display name with spaces replaced by hyphens
- resolve_custom_provider(name, custom_providers) resolves from config.yaml custom_providers list
- Handles bare "custom" fallback for corrupt state from prior model-switch bug (GH #17478)
- File is 770 lines total; read was truncated at line 647

## Concepts
- provider resolution
- config.yaml providers
- custom provider slug
- ProviderDef

## Files
- `/Volumes/AI/hermes-agent/hermes_cli/providers.py`

_Importance: 4 · Confidence: 1_
