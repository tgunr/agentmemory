---
type: Search
title: Found release_bundle and extern_plist config in Cargo.toml
description: Searched /Users/davec/Work/openwarp/app/Cargo.toml for bundle configuration keys
resource: agentmemory://observation/obs_mudwcyxi_ac9d8bb601ac
tags: ["Cargo.toml workspace configuration", "release_bundle", "extern_plist", "search"]
timestamp: 2026-09-23T09:24:53.332710+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

Searched Cargo.toml for release_bundle and extern_plist keys. Found extern_plist set to an empty array on line 721 and release_bundle listing two workspace members on line 827. This reveals how the app configures embedded assets and release bundling.

## Facts
- Line 721: extern_plist = []
- Line 827: release_bundle = ["rust-embed/debug-embed", "warp_core/release_bundle"]
- Total matches: 2 in /Users/davec/Work/openwarp/app/Cargo.toml

## Concepts
- Cargo.toml workspace configuration
- release_bundle
- extern_plist

## Files
- `/Users/davec/Work/openwarp/app/Cargo.toml`

_Importance: 3 · Confidence: 1_
