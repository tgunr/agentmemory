---
type: Search
title: Search for microphone access query implementation
description: Investigating enable_windowless_microphone_access_query usage and definition
resource: agentmemory://observation/obs_mxos7dq0_058207aa3a13
tags: ["windowless microphone access", "Rust backend implementation", "headless vs GUI launch modes", "search"]
timestamp: 2026-12-15T14:13:09.048933+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The user searched for the implementation of enable_windowless_microphone_access_query to understand how microphone authorization is handled in windowless/non-headless modes. The search revealed the call site in the main application logic and the corresponding implementation in the warpui crate.

## Facts
- In app/src/lib.rs, app_builder.enable_windowless_microphone_access_query() is called if !launch_mode.is_headless().
- The method is defined in crates/warpui/src/platform/app.rs at line 67.
- The implementation in crates/warpui/src/platform/app.rs checks if the backend is AppBackend::Windowless and then calls inner.enable_microphone_access_query().

## Concepts
- windowless microphone access
- Rust backend implementation
- headless vs GUI launch modes

## Files
- `app/src/lib.rs`
- `crates/warpui/src/platform/app.rs`

_Importance: 5 · Confidence: 1_
