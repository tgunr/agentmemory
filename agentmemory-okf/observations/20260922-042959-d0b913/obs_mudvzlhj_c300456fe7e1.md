---
type: Search
title: Search for keychain/secure storage references in Rust files
description: git grep across HEAD for kSecClass, SecItemAdd, keychain in *.rs
resource: agentmemory://observation/obs_mudvzlhj_c300456fe7e1
tags: ["keychain", "secure storage", "SecItemAdd", "kSecClass", "search"]
timestamp: 2026-09-23T09:14:29.381676+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

A grep across the repository's Rust sources located five files referencing macOS keychain/secure storage APIs or terms. These files are the likely touchpoints for keychain integration and secure credential persistence.

## Facts
- Command searched HEAD for kSecClass, SecItemAdd, or keychain in *.rs files
- Matched 5 files: app/src/lib.rs, crates/ai/src/api_keys.rs, crates/warp_core/src/paths.rs, crates/warp_server_auth/src/user/persistence.rs, crates/warpui_extras/src/secure_storage/mac.rs
- Exit code 0, no errors

## Concepts
- keychain
- secure storage
- SecItemAdd
- kSecClass

## Files
- `app/src/lib.rs`
- `crates/ai/src/api_keys.rs`
- `crates/warp_core/src/paths.rs`
- `crates/warp_server_auth/src/user/persistence.rs`
- `crates/warpui_extras/src/secure_storage/mac.rs`

_Importance: 3 · Confidence: 1_
