---
type: Search
title: Located get_compatible_custom_providers definition and provider resolution flow
description: Grep across hermes_cli Python package to map custom provider config handling
resource: agentmemory://observation/obs_msal4sm3_cd9c3eed187a
tags: ["provider configuration resolution", "config.yaml providers and custom_providers sections", "models.dev catalog", "provider alias overrides", "Python grep discovery", "search"]
timestamp: 2026-08-01T16:27:52.910761+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

A grep search traced get_compatible_custom_providers to hermes_cli/config.py:4883 and found its callers in auth_commands, doctor, inventory, and config itself. The same search revealed the provider resolution pipeline in hermes_cli/providers.py, where models.dev catalogs and overlays are combined with user-defined providers/custom_providers entries, with user config taking precedence over built-in aliases. This establishes the code paths for custom provider configuration and runtime lookups.

## Facts
- Definition of get_compatible_custom_providers is in hermes_cli/config.py:4883
- Call sites: hermes_cli/config.py:4955, 5033, 5101 (also comment at 5581 noting runtime reads via this function and old list removed)
- Import/use in hermes_cli/auth_commands.py:43 (import) and :49 (iteration over entries)
- Re-exported/documented in hermes_cli/doctor.py:757 and hermes_cli/inventory.py:19
- hermes_cli/providers.py builds provider registry dynamically from models.dev catalog (109+ providers with base URLs, env vars, display info) plus Hermes overlays (nous, openai-codex, etc.)
- User config has two forms: providers: dict in config.yaml resolved by resolve_user_provider (~line 578) and custom_providers: list resolved by a separate resolver (~line 630)
- resolve_user_provider at ~578 accepts user_config providers dict and canonical slug; custom_providers resolution at ~628-644 iterates list entries and builds canonical slug (~617)
- Provider resolution priority: user-defined config providers win over built-in alias table; user_providers checked FIRST for raw name then canonical name so a configured providers.openai overrides the built-in
- Endpoint resolution includes URL heuristics for custom/unknown providers and checks other providers' endpoints; known providers still subject to URL heuristics for special endpoints

## Concepts
- provider configuration resolution
- config.yaml providers and custom_providers sections
- models.dev catalog
- provider alias overrides
- Python grep discovery

## Files
- `hermes_cli/config.py`
- `hermes_cli/providers.py`
- `hermes_cli/auth_commands.py`
- `hermes_cli/doctor.py`
- `hermes_cli/inventory.py`

_Importance: 4 · Confidence: 1_
