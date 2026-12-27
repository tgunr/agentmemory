---
type: discovery
title: OpenWarp keychain AgentProviderSecrets inspection
description: macOS keychain item "AgentProviderSecrets" contains 5 provider secret entries; registeredProviders absent
resource: agentmemory://observation/obs_muct4tjz_ac16fb677a13
tags: ["keychain", "agent provider secrets", "OpenWarp", "credential storage", "discovery"]
timestamp: 2026-09-22T15:06:48.091545+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Inspected the OpenWarp app's macOS keychain to understand how agent provider credentials are persisted. AgentProviderSecrets is a JSON dict mapping provider/instance identifiers to secret tokens; registeredProviders is not stored as a separate keychain item, implying provider registration metadata lives elsewhere. Secrets were redacted by length/prefix.

## Facts
- security service "dev.openwarp.OpenWarp", account "AgentProviderSecrets" exists; JSON dict with 5 keys
- Keys: empty string, and UUIDs 42e763a7-..., eecd1547-..., 2fefe293-..., 348e7f95-...
- One entry value is "s2_6d05b68070aa44bdaf2cdab50e3dc0f2"; others are ~268-312 char secrets (JWT/sk-style, redacted)
- Two entries (2fefe293 and 348e7f95) share identical secret hash sha12=5c64bb5f868f
- security service "dev.openwarp.OpenWarp", account "registeredProviders" not found in keychain (SecKeychainSearchCopyNext error)

## Concepts
- keychain
- agent provider secrets
- OpenWarp
- credential storage

## Files
- `/tmp/aps.json`

_Importance: 5 · Confidence: 1_
