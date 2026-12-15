---
type: discovery
title: OpenWarp BYOP/Kilo Provider Documentation
description: Internal knowledge base for agent provider configuration and debugging
resource: agentmemory://observation/obs_mxokhq2o_c56bcaa7151c
tags: ["BYOP (Bring Your Own Provider)", "macOS keychain integration", "OpenWarp configuration", "API auth debugging", "settings.toml", "discovery"]
timestamp: 2026-12-15T10:37:14.688522+00:00
source: agentmemory
session_id: local-7a62d75ce943f691f2c9347f93e9fe34a3728edb5a321b9b7d0907fe43644c14
importance: 7
confidence: 1
---
# Summary

Retrieved technical documentation for OpenWarp provider (BYOP/Kilo) management. This covers configuration paths, keychain storage mechanisms, specific 401 error signatures for auth debugging, and verification workflows.

## Facts
- Live config is at `~/.openwarp/settings.toml`; `~/Library/Application Support/dev.openwarp.OpenWarp/` contains sqlite/JSON/MCP logs but no TOML.
- Provider entries in `[agents.warp_agent] providers[]` require a non-empty UUID `id` to avoid configuration errors.
- API keys are stored in macOS keychain under service `dev.openwarp.OpenWarp`; account `AgentProviderSecrets` holds a JSON map of `{provider_id: key}`.
- `401 PAID_MODEL_AUTH_REQUIRED` indicates a missing/empty Authorization header, whereas `401 INVALID_TOKEN` indicates a bad key.
- `Bearer` prefix is mandatory for the Kilo gateway.
- `~/Library/Logs/warp-oss.log` is for rebuilt binaries; `~/Library/Logs/openwarp.log` is for packaged apps.
- Settings sync (`is_settings_sync_enabled = true`) can overwrite manual edits if the app is running during the edit.

## Concepts
- BYOP (Bring Your Own Provider)
- macOS keychain integration
- OpenWarp configuration
- API auth debugging
- settings.toml

## Files
- `~/.openwarp/settings.toml`
- `~/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite`
- `~/Library/Logs/warp-oss.log`
- `~/Library/Logs/openwarp.log`

_Importance: 7 · Confidence: 1_
