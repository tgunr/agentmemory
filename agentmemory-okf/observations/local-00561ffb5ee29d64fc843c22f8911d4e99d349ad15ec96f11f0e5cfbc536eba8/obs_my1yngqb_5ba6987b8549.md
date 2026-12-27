---
type: Search
title: Search for web password/auth references across codebase
description: Investigated HERMES_WEB_PASSWORD and basic_auth handling
resource: agentmemory://observation/obs_my1yngqb_5ba6987b8549
tags: ["basic auth", "web server credentials", "password handling", "search"]
timestamp: 2026-12-24T19:34:37.427132+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 4
confidence: 1
---
# Summary

A multi-command search inspected where web/basic-auth passwords are handled. The key web entry point is hermes_cli/web_server.py basic_auth logic; password handling is otherwise centralized in vault and config credential utilities. Output truncation limited visibility into config.yaml and .env contents.

## Facts
- git grep for HERMES_WEB_PASSWORD and password patterns found no direct env-var usage in hermes_cli/hermes/tools/plugins/agent/web; only internal password-field references
- hermes_cli/web_server.py:1004 checks basic_auth credentials via ba.get("username") and ba.get("password_hash") or ba.get("password")
- agent/vault_backends/local.py:61 reads secret.get("password"); agent/vault_store.py:751 validates identifier/secret password
- config_defaults.py around line 395 shows cache settings (cache_enabled, cache_ttl_minutes, cache host rules)
- Command output was truncated; full results for config.yaml and .env inspection not fully visible

## Concepts
- basic auth
- web server credentials
- password handling

## Files
- `hermes_cli/web_server.py`
- `hermes_cli/config_defaults.py`
- `agent/vault_backends/local.py`

_Importance: 4 · Confidence: 1_
