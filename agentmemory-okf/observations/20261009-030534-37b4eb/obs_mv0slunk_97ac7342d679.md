---
type: discovery
title: OpenWarp BYOP provider config and keychain debugging reference
description: skill_view for openwarp-providers
resource: agentmemory://observation/obs_mv0slunk_97ac7342d679
tags: ["OpenWarp BYOP provider config", "macOS keychain secret management", "API auth debugging 401 PAID_MODEL_AUTH_REQUIRED vs INVALID_TOKEN", "OpenWarp agent providers", "discovery"]
timestamp: 2026-10-09T09:58:31.263503+00:00
source: agentmemory
session_id: 20261009_030534_37b4eb
importance: 5
confidence: 1
---
# Summary

Retrieved the openwarp-providers skill documentation covering BYOP provider configuration in settings.toml, macOS keychain secret storage, 401 error diagnosis for Kilo gateway, log locations, and verification workflow. The content emphasizes that empty provider IDs cause auth failures, PAID_MODEL_AUTH_REQUIRED indicates missing credentials rather than paid-tier issues, and keys must never be echoed in chat or logs.

## Facts
- Live config is ~/.openwarp/settings.toml; Application Support dir holds only warp.sqlite, models-dev.json, MCP logs
- Each [agents.warp_agent] providers[] entry needs non-empty uuid id, clean name, api_type open_ai_resp, base_url, kind="open_ai_compatible", and models[] list
- Empty provider id triggers "requires a configured BYOP provider" with SaveAgentProviderEdits { provider_id: "" } log
- API keys stored in macOS keychain service dev.openwarp.OpenWarp; AgentProviderSecrets account is JSON map {provider_id: key}
- After changing a provider id, re-save key under new id — old entries are stale, not migrated
- Live log is ~/Library/Logs/warp-oss.log for rebuilt binary; packaged app uses ~/Library/Logs/openwarp.log plus rotation
- JWT-mask logs with sed -E 's/eyJ[A-Za-z0-9._-]{20,}/<JWT-MASKED>/g' before display
- 401 PAID_MODEL_AUTH_REQUIRED means no usable Authorization header on Kilo, not a paid tier issue; INVALID_TOKEN means bad/revoked key
- Kilo gateway treats bare Authorization: <key> without Bearer prefix same as no header
- BYOP logic ships in binary, not local source; diagnose via config, keychain, logs, HTTP probes
- Never echo API keys; hash-compare keychain secrets instead; keys pasted in chat must be rotated

## Concepts
- OpenWarp BYOP provider config
- macOS keychain secret management
- API auth debugging 401 PAID_MODEL_AUTH_REQUIRED vs INVALID_TOKEN
- OpenWarp agent providers

## Files
- `~/.openwarp/settings.toml`
- `~/Library/Application Support/dev.openwarp.OpenWarp/`
- `~/Library/Logs/warp-oss.log`
- `~/Library/Logs/openwarp.log`

_Importance: 5 · Confidence: 1_
