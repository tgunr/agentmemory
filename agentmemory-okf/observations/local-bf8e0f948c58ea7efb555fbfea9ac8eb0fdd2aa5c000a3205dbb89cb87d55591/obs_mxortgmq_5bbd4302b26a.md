---
type: discovery
title: OpenWarp BYOP/Kilo Provider Configuration & Debugging
description: Technical documentation for OpenWarp agent providers and keychain management
resource: agentmemory://observation/obs_mxortgmq_5bbd4302b26a
tags: ["BYOP (Bring Your Own Provider)", "macOS Keychain", "TOML configuration", "API Authentication Debugging", "JWT masking", "Kilo gateway", "discovery"]
timestamp: 2026-12-15T14:02:19.634988+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 7
confidence: 1
---
# Summary

The user accessed the `openwarp-providers` skill to understand how to configure and debug OpenWarp BYOP (Bring Your Own Provider) and Kilo gateway integrations. This includes specific details on TOML structures, keychain storage mechanisms, and differentiating between auth error signatures.

## Facts
- Live configuration is located at `~/.openwarp/settings.toml`.
- API keys are stored in macOS keychain under service `dev.openwarp.OpenWarp` as `AgentProviderSecrets` or individual generic-password items.
- Provider entries in `settings.toml` require a non-empty `id` (UUID); empty IDs cause configuration errors.
- Kilo gateway error `401 PAID_MODEL_AUTH_REQUIRED` indicates a missing `Authorization` header, not necessarily a billing issue.
- `401 INVALID_TOKEN` specifically indicates an invalid or revoked key.
- `~/Library/Logs/warp-oss.log` is used for rebuilt binaries, while `~/Library/Logs/openwarp.log` is for packaged apps.
- Settings sync (`is_settings_sync_enabled = true`) can overwrite manual `settings.toml` edits if the app is running.

## Concepts
- BYOP (Bring Your Own Provider)
- macOS Keychain
- TOML configuration
- API Authentication Debugging
- JWT masking
- Kilo gateway

## Files
- `~/.openwarp/settings.toml`
- `~/Library/Logs/warp-oss.log`
- `~/Library/Logs/openwarp.log`

_Importance: 7 · Confidence: 1_
