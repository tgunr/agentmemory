---
type: CommandRun
title: Inspect macOS keychain services and managed_secrets crate layout
description: Look for openwarp/warp/kilo keychain entries and storage backend in managed_secrets
resource: agentmemory://observation/obs_muct34jk_4b878125c51e
tags: ["macOS keychain", "secret storage backend", "managed_secrets crate", "commandrun"]
timestamp: 2026-09-22T15:05:29.018691+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A macOS keychain dump shows OpenWarp/Warp service identifiers and AgentProviderSecrets account, but no kilo-specific secret entries. The managed_secrets crate appears to use a client/envelope/GCP-based storage model rather than direct macOS keychain access in its top-level source files.

## Facts
- Keychain accounts include "AgentProviderSecrets" and "registeredProviders"; services include "dev.openwarp.OpenWarp", "dev.warp.Warp-Preview", "dev.warp.Warp-Stable", "dev.warp.WarpOss", and "dev.openwarp.OpenWarp"
- Only kilo-related keychain match is "builder.kiloapps.io" (srvr), likely unrelated to secrets storage
- managed_secrets crate has files: client.rs, envelope/, envelope.rs, envelope_tests.rs, gcp.rs, gcp_tests.rs, lib.rs, manager.rs, secret_value.rs, secret_value_tests.rs
- No matches for "keychain/Keychain/service_name/ServiceName" in managed_secrets/src/*.rs (only top-level .rs files grepped)

## Concepts
- macOS keychain
- secret storage backend
- managed_secrets crate

## Files
- `/Users/davec/Work/openwarp/crates/managed_secrets/src/client.rs`
- `/Users/davec/Work/openwarp/crates/managed_secrets/src/manager.rs`
- `/Users/davec/Work/openwarp/crates/managed_secrets/src/lib.rs`

_Importance: 4 · Confidence: 1_
