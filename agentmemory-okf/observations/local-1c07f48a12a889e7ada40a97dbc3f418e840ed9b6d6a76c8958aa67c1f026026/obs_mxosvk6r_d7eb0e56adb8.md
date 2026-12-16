---
type: discovery
title: OpenWarp BYOP/Kilo provider configuration and debugging
description: Detailed technical documentation for OpenWarp agent providers
resource: agentmemory://observation/obs_mxosvk6r_d7eb0e56adb8
tags: ["BYOP (Bring Your Own Provider)", "macOS keychain integration", "OpenWarp settings configuration", "API authentication debugging", "Kilo gateway error codes", "discovery"]
timestamp: 2026-12-15T14:31:57.171906+00:00
source: agentmemory
session_id: local-1c07f48a12a889e7ada40a97dbc3f418e840ed9b6d6a76c8958aa67c1f026026
importance: 7
confidence: 1
---
# Summary

The agent retrieved internal documentation for the 'openwarp-providers' skill. This provides critical information on where configuration files, logs, and keychain secrets are located, and how to distinguish between different 401 authentication error states.

## Facts
- Live configuration is stored in `~/.openwarp/settings.toml`.
- API keys are stored in macOS keychain under service `dev.openwarp.OpenWarp` (account `AgentProviderSecrets`).
- Empty `id = ""` in provider config causes "requires a configured BYOP provider" errors.
- OSS logs are at `~/Library/Logs/warp-oss.log`; packaged app logs are at `~/Library/Logs/openwarp.log`.
- 401 `PAID_MODEL_AUTH_REQUIRED` indicates a missing Authorization header, not an invalid key.
- 401 `INVALID_TOKEN` indicates an invalid or revoked key.
- `[account] is_settings_sync_enabled = true` can overwrite manual `settings.toml` edits if the app is running.

## Concepts
- BYOP (Bring Your Own Provider)
- macOS keychain integration
- OpenWarp settings configuration
- API authentication debugging
- Kilo gateway error codes

## Files
- `~/.openwarp/settings.toml`
- `~/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite`
- `~/Library/Logs/warp-oss.log`
- `~/Library/Logs/openwarp.log`

_Importance: 7 · Confidence: 1_
