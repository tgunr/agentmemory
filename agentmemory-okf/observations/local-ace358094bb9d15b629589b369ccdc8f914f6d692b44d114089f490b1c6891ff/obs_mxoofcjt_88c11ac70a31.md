---
type: discovery
title: OpenWarp Provider Configuration and Troubleshooting Guide
description: Technical documentation for OpenWarp BYOP/Kilo providers, keychain, and auth
resource: agentmemory://observation/obs_mxoofcjt_88c11ac70a31
tags: ["BYOP (Bring Your Own Provider)", "macOS Keychain", "TOML configuration", "JWT masking", "Authentication debugging", "discovery"]
timestamp: 2026-12-15T12:27:22.313976+00:00
source: agentmemory
session_id: local-ace358094bb9d15b629589b369ccdc8f914f6d692b44d114089f490b1c6891ff
importance: 7
confidence: 1
---
# Summary

The user accessed the `openwarp-providers` skill which provides critical technical details for debugging OpenWarp BYOP/Kilo provider configurations, keychain management, and authentication errors. This information is essential for resolving 401 errors and ensuring correct TOML configuration and keychain sync.

## Facts
- Live config is at `~/.openwarp/settings.toml`; `~/Library/Application Support/dev.openwarp.OpenWarp/` contains SQLite, JSON, and MCP logs but no TOML.
- API keys are stored in macOS keychain under service `dev.openwarp.OpenWarp` (account `AgentProviderSecrets` or per-provider UUID generic-passwords).
- A 401 `PAID_MODEL_AUTH_REQUIRED` error on the Kilo gateway indicates a missing or empty Authorization header, not necessarily a payment issue.
- A 401 `INVALID_TOKEN` error indicates an invalid or revoked key.
- Changing a provider's ID requires re-saving the keychain secret; old entries are not migrated.
- Logs: `~/Library/Logs/warp-oss.log` (rebuilt binary) vs `~/Library/Logs/openwarp.log` (packaged app).

## Concepts
- BYOP (Bring Your Own Provider)
- macOS Keychain
- TOML configuration
- JWT masking
- Authentication debugging

## Files
- `~/.openwarp/settings.toml`
- `~/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite`
- `~/Library/Logs/warp-oss.log`
- `~/Library/Logs/openwarp.log`

_Importance: 7 · Confidence: 1_
