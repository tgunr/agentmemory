---
type: FileRead
title: Read gateway/config.py config loading section
description: Inspected load_gateway_config and related layering/validation helpers
resource: agentmemory://observation/obs_mxma943h_edbb68dbd639
tags: ["gateway config loading", "YAML fallback", "env overrides", "placeholder token validation", "fileread"]
timestamp: 2026-12-13T20:15:04.445538+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

The command read part of gateway/config.py covering gateway configuration loading and validation. It shows layered configuration construction with YAML overlay fallback, environment overrides, version tracking, and token validation. This is routine source inspection and does not indicate a code change.

## Facts
- load_gateway_config prioritizes env, then ~/.hermes/config.yaml, legacy gateway.json, then defaults.
- strict=True raises config.yaml failures instead of falling back to env plus gateway.json.
- Config loading uses a yaml_env_transaction and sets loaded_version on each platform config.
- _load_gateway_config_layers deep-copies legacy data before overlaying YAML, then applies env overrides and validates.
- _validate_gateway_config warns on empty enabled platform tokens and rejects placeholder tokens when has_usable_secret is available.

## Concepts
- gateway config loading
- YAML fallback
- env overrides
- placeholder token validation

## Files
- `gateway/config.py`

_Importance: 3 · Confidence: 1_
