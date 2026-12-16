---
type: Search
title: Search for data_domain usage in OpenWarp
description: Grep results for data_domain implementation and usage
resource: agentmemory://observation/obs_mxosdmak_0057c6e6c947
tags: ["Rust", "data domain", "channel state", "secure storage service", "search"]
timestamp: 2026-12-15T14:18:00.092636+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The agent searched for all occurrences of "data_domain" to understand how it is defined and used within the system. This revealed the logic for generating domain names based on application IDs and profiles, as well as how it interacts with the secure storage service name.

## Facts
- data_domain() in crates/warp_core/src/channel/state.rs returns a formatted string: "{app_id}-{profile}" if a profile exists, otherwise just "{app_id}".
- app/src/lib.rs uses data_domain() to construct a secure_storage_service_name via launch_mode.
- The implementation of data_domain() relies on Self::data_profile() and Self::app_id().

## Concepts
- Rust
- data domain
- channel state
- secure storage service

## Files
- `crates/warp_core/src/channel/state.rs`
- `app/src/lib.rs`

_Importance: 5 · Confidence: 1_
